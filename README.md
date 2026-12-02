# webalert-agent

Releases of the [Webalert](https://web-alert.io) server agent. This repository
holds the release files only: the source is not public yet.

`webalert-agent` reports a Linux server's health to Webalert: CPU, memory,
disks and disk I/O, network, the systemd services you choose and, if you turn
them on, error lines from your logs and the state of your Docker containers.
Webalert shows the server under **Servers** and alerts you, through your
channels and on-call schedules, when a disk fills up or turns read-only,
memory runs out, a process is killed for memory, a service or container
fails, errors pile up in a log or the server stops reporting. It is one small static binary run by systemd as an unprivileged
user. It only makes outbound HTTPS requests to the Webalert API (and, if you
add an AWS collector, to AWS for this instance's own metrics) and listens on
no port unless you add a StatsD collector, which receives on the loopback
only (or on addresses you allow in agent.yaml).

From 0.5.0 it can also fix things and watch anything: safe automatic fixes
(disk cleanups, log rotation, certificate renewal), restarts you approve, local
checks and custom metrics (Prometheus endpoints, access logs, MySQL/MariaDB,
Postgres, Redis, JSON status pages; from 0.8.0 also StatsD, network driver
statistics and AWS CloudWatch), and with Webalert AI SRE an AI that
diagnoses incidents and, on servers you put on Autopilot, runs safe fixes
itself. All of that is off until root turns it on with one confirmed command
on the server (see "Fixes, checks and metrics" below).

## Install

The quickest way: in the Webalert app, **Servers**, **Add server**, copy the
one line it shows and run it on the server. It installs, enrolls and starts the
agent:

```sh
curl -fsSL https://web-alert.io/agent/releases/latest/download/install.sh | sudo sh -s -- --token wae_…
```

(The token is visible in `ps` and shell history while it runs; use
`WEBALERT_TOKEN=wae_… ` in the environment or `--token-file FILE` to avoid
that.)

**Autoscaling groups** (AWS Auto Scaling, Google Cloud instance groups, Azure
scale sets): put this in the launch template's user data with the group's key
from the app. Each instance joins the group when it boots, and leaves quietly
when it's removed:

```sh
curl -fsSL https://web-alert.io/agent/releases/latest/download/install.sh | sh -s -- --group-key wag_… --with-actions --with-config
```

To only install, without enrolling:

```sh
curl -fsSL https://web-alert.io/agent/releases/latest/download/install.sh | sudo sh
```

The script checks the system, downloads the package for the server's
architecture, checks the signature on `SHA256SUMS` with the Webalert release key
built into the script, checks the package against `SHA256SUMS`, then installs
it. It stops before changing anything if a check fails. Without `--token` or
`--group-key` nothing is enrolled or started: the script prints the next steps.

To upgrade, run the same command again. It keeps `/etc/webalert/agent.yaml`
and the enrollment, and restarts the agent if it was running.

A specific version:

```sh
curl -fsSL https://web-alert.io/agent/releases/latest/download/install.sh | sudo WEBALERT_AGENT_VERSION=0.3.0 sh
```

### Read it before running it

```sh
curl -fsSLO https://web-alert.io/agent/releases/latest/download/install.sh
less install.sh
sudo sh install.sh
```

## Supported systems

x86_64 or aarch64 (arm64), with systemd and cgroup v2: Ubuntu 22.04 and later,
Debian 11 and later, RHEL, Alma and Rocky 9, Amazon Linux 2023. The installer
needs `curl` or `wget` and OpenSSL 1.1.1 or later (there on all of these; if
not, it says how to install them).

## Verify a download by hand

Every release has:

| File | What |
|---|---|
| `webalert-agent-<version>-x86_64.tar.gz` | the agent for x86_64, with its install files |
| `webalert-agent-<version>-aarch64.tar.gz` | the same for aarch64 (arm64) |
| `install.sh` | the installer above |
| `release-signing.pub.pem` | the release signing public key (Ed25519) |
| `SHA256SUMS` | SHA-256 of each file above |
| `SHA256SUMS.sig` | Ed25519 signature of `SHA256SUMS` |

The release key's fingerprint (SHA-256 of the DER public key) is:

```
3e081ae0977f839114fda6e13fbd80c5e5a413e92c2629a7b18aa0c52a2cf74c
```

The key itself:

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAv5YxsdWMIQMOgswrDnRX2tk5LwOHAkD9M5uWB99P5/o=
-----END PUBLIC KEY-----
```

To check a release and install from it without `install.sh` (OpenSSL 1.1.1 or
later; macOS's LibreSSL cannot check Ed25519, use Homebrew's `openssl@3`):

```sh
V=0.3.0
A=$(uname -m)    # x86_64 or aarch64
B=https://web-alert.io/agent/releases/download/v$V
curl -fsSL --remote-name-all "$B/webalert-agent-$V-$A.tar.gz" "$B/SHA256SUMS" "$B/SHA256SUMS.sig"

cat > release-signing.pub.pem <<'EOF'
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAv5YxsdWMIQMOgswrDnRX2tk5LwOHAkD9M5uWB99P5/o=
-----END PUBLIC KEY-----
EOF
openssl pkey -pubin -in release-signing.pub.pem -outform DER | openssl dgst -sha256
#   must end in 3e081ae0977f839114fda6e13fbd80c5e5a413e92c2629a7b18aa0c52a2cf74c

openssl pkeyutl -verify -pubin -inkey release-signing.pub.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
#   Signature Verified Successfully

sha256sum -c --ignore-missing SHA256SUMS
#   webalert-agent-0.3.0-x86_64.tar.gz: OK

tar xzf "webalert-agent-$V-$A.tar.gz"
cd "webalert-agent-$V-$A"
sudo sh install.sh ./webalert-agent
```

If the signature check fails, do not install: something changed the files after
they were signed.

## What it collects

Every 15 seconds (configurable), one sample of about 1 KB: CPU use, load and
process count, memory and swap, out-of-memory kills, network bytes in and out
(loopback excluded), per disk the size, use, inodes, whether it is read-only
and its reads and writes per second, and for each service you list its state,
restarts and memory. With the first report and when they change: hostname, OS,
kernel, architecture, CPU count, memory size, boot time, whether the clock is
NTP-synchronized and the server's IPv4 addresses. Enrollment sends a SHA-256
hash of `/etc/machine-id`, never the id itself.

Two things are off until you turn them on in `/etc/webalert/agent.yaml`:

- **Logs**: for the journald units and log files you list, the number of new
  lines matching a pattern (errors by default). With `send_log_lines: true` it
  also sends every matching line with its stack trace, for the searchable log
  explorer in Webalert (kept 14 days), at most 1,000 lines per report. Before
  sending it removes passwords, tokens, cookies, credentials in URLs, email
  and IP addresses. That works by pattern, so check a server's lines with
  `webalert-agent preview` first.
- **Docker** (`docker: true`): per container its name, image, state, health,
  restarts and exit code, read from the Docker socket. It never reads
  container contents, environment variables or logs.

It reads no other files. `webalert-agent preview` shows exactly what would be
sent, without sending it.

## Fixes, checks and metrics (0.5.0)

- **Fixes**: a second service, `webalert-actions`, runs as root but only the
  fixes listed in the root-owned `/etc/webalert/actions.yaml`, built from fixed
  templates. Safe ones (cleanups, log rotation, certificate renewal) can run on
  their own; restarts and AI-written scripts run only on an order signed by
  Webalert after a person approved it, or by Autopilot if you allowed that on
  the server. Every order is checked (signature, this machine, expiry,
  single use), there are caps and a 7-day practice run, and everything is
  logged.
- **Checks and custom metrics**: read-only, on the server itself only
  (localhost): health URLs, ports, backup age, processes, certificates,
  Prometheus endpoints, access logs, MySQL/MariaDB, Postgres and Redis status.
  Database passwords stay in a file on the server and are never sent.
- **One confirmed command**: changes chosen in the app arrive as
  `sudo webalert-agent actions apply CODE` or `sudo webalert-agent config apply
  CODE`. Each shows the exact change and what the agent will newly read, and
  asks before saving. Webalert can never change what runs on the server by
  itself.

The full guide (configuration, commands, alerts, troubleshooting, security) is
the `README.md` inside each package.

## What's new in 0.9.0

- **Docker 29:** the agent reports containers again on Docker 29, which sends
  `"Ports": null` for a container without ports; 0.8.x reported none there.
- **Containers by what they run, not their random names:** a container started
  by ECS or Docker Compose is reported as its service (`<project>/<service>`, or
  the ECS task family and container), with how many replicas run. A redeploy
  that replaces the container no longer looks like one container stopping and
  another starting.
- **ECS services:** an AWS collector can read the services of the ECS cluster
  the server belongs to (`sources: [ecs_services]`, with `ecs:ListServices` and
  `ecs:DescribeServices` for the instance's role; set up from Webalert it also
  needs the word `ecs` in `remote_config.allow`): desired, running and pending
  tasks per service, and whether a deployment failed. Numbers only: no task
  definitions, environment or event text leave the server.
- **Kubernetes:** the agent runs in a cluster (EKS, GKE, AKS, k3s, …) as a
  DaemonSet on every node and one read-only reader for the cluster's
  workloads. In Webalert: **Servers**, **Add server**, **A Kubernetes
  cluster**. You get a key and one Helm command to run where `kubectl` reaches
  the cluster:

      helm repo add webalert https://web-alert.io/agent/helm
      helm install webalert webalert/webalert-agent -n webalert --create-namespace \
        --set groupKey=wag_...

  Webalert then alerts per workload, never per pod: crash loops, OOM kills,
  images that can't be pulled, pods that can't be scheduled, stuck rollouts,
  too few replicas, nodes that are NotReady or under pressure, and failed
  CronJobs, plus memory and CPU against limits and volumes filling up. Both
  parts are read-only: they never read Secrets, ConfigMaps or pod logs. Each
  node counts as a server; the cluster reader is free. The image is
  `ghcr.io/web-alert/webalert-agent`.

## What's new in 0.8.6

- With `services: auto`, the agent now says which units auto found. Webalert
  alerts on those only when they **fail** (crash, error exit, killed, timed
  out) or keep restarting, not when they stop cleanly: a job that finished
  (cloud-init, dmesg), a daemon idle until its socket wakes it (snapd), or a
  stop on purpose. Services you list in `agent.yaml` (or under `include:`)
  must keep running and still alert when they stop.
- `services: auto` now also watches an enabled service that its socket starts
  (docker, rsyslog). Services a timer or path starts are still left out.
- The one-line installer's hints show the web-alert.io address.

## What's new in 0.8.5

- The one-line installer (`install.sh` from the release) takes
  `--with-remote-config` and `--with-probes`, the options the Add server
  command uses since 0.8.4. In 0.8.4 only the package's own `install.sh` took
  them, so the one-line command stopped with "unknown option".

## What's new in 0.8.4

- **Monitoring set up from the start.** `install.sh --token … --with-remote-config`
  (and `enroll --with-remote-config` with a token) lets Webalert add
  collectors, checks and log watches on this server right after it connects,
  as `config allow` would: read and measure only, files under `/var/log`, and
  never a command. The Add server command has it while "Let Webalert set up
  monitoring" is ticked. Turn it off any time with
  `sudo webalert-agent config allow --off`.
- **Webalert AI can look around from the start.** `install.sh --token … --with-probes`
  writes an `actions.yaml` with only `allow_probes: true` (no fixes) when
  there is none yet, and starts `webalert-actions`, so the first review can
  run read-only probes (services, listeners, log samples, cron jobs, disk
  use). An existing `actions.yaml` is never changed. The Add server command
  has it while "Let Webalert AI look around the server" is ticked.

## What's new in 0.8.3

- **Every service is watched on a new install.** `services: auto` watches
  each enabled service and socket (and ones enabled later) and running
  instances such as `postgresql@16-main`. It leaves out one-shot jobs, units a
  timer or socket starts, units whose start condition failed and units that
  have been off since boot. A unit that failed is always kept. An existing
  `agent.yaml` keeps its own list; add `services: auto` to get the same, or
  `services: { auto: true, include: [...], exclude: [...] }`.
- **Standing fixes.** A new fix template, `run-script`, runs a script a person
  approved once (by applying it with `sudo webalert-agent actions apply`)
  whenever its trigger holds: a service down, a disk filling, a container
  down. The script is checked against the denylist, runs with a timeout and
  the usual cooldown and daily caps, and every run is in the audit log.
  `actions apply` shows the script line by line before you confirm.
- **Certificates.** `web_sites` shows the TLS certificate each nginx site
  serves, and `cert_info` can read a certificate nginx serves wherever it is.
- The denylist also refuses scripts that touch Webalert's own config or stop
  its services. No new permissions, and the agent still listens on no port.

## What's new in 0.8.2

- **More memory headroom.** The `webalert-agent` and `webalert-actions`
  services now allow up to 256 MB (`MemoryMax=256M`), with the kernel
  reclaiming from 192 MB (`MemoryHigh=192M`), up from 64 MB. The agent itself
  still uses about 10 MB, but `journalctl` (for journald log sources) and
  probe commands run inside the same limit, and on a server with a few GB of
  journal `journalctl` alone can map about 60 MB. On such servers 64 MB could
  get the agent killed for running out of memory. The installer writes the new
  limits when you upgrade.
- Nothing else changes: no new permissions, and the agent still listens on no
  port.

## What's new in 0.8.1

- **Webalert AI finds more to measure.** The `metrics_endpoints` probe also
  asks `/actuator/prometheus`, `/q/metrics`, `/metrics/prometheus`, `/api/metrics`, `/debug/vars`, `/status?json`, `/stats`, `/nginx_status`, `/server-status?auto` and `/_cluster/health` (Spring Boot, Quarkus, Go expvar,
  Elasticsearch and more), and looks at the ports your Docker containers
  publish, named after the container. Ports a container does not publish are
  listed so you know why they cannot be read: collectors read the loopback
  only.
- **`services_detect` names MongoDB, Elasticsearch/OpenSearch, RabbitMQ and
  memcached** when they run, with where their metrics are.
- Nothing else changes: no new permissions, and the agent still listens on no
  port.

## What's new in 0.8.0

- **MySQL/MariaDB replication state** for every replication channel:
  `mysql.replica.io_running`, `sql_running` and `running` (1 or 0), and the
  last IO and SQL error numbers (numbers only, never the error text). A
  named channel gets the label `channel`; a single-source replica keeps its
  `mysql.replica.seconds_behind` series as before. On MariaDB 10.5 and
  later, add `GRANT SLAVE MONITOR ON *.* TO 'webalert'@'localhost';` (the
  collector's error says which grant is missing). Any other numeric column
  of the replica status (positions, relay log space, ...) is available as
  `mysql.replica.<column>` when the collector's `include` names it
  (`mysql.replica.*_pos`, say); `mysql.replica.*` keeps the derived series
  only, so the default set does not grow.
- **`extra_counters`** for MySQL/MariaDB: counter globs added to the
  default list, where `counters` replaces it.
- **Buffer-pool rates by default:** `innodb_buffer_pool_reads`,
  `_read_requests`, `_write_requests` and `_pages_flushed` are now counted
  as per-second rates. Where one of these series already existed as a
  gauge, it becomes a rate in place and its chart shows one step.
- **`statsd` collector:** receives StatsD and DogStatsD on UDP, on the
  loopback by default (port 8125), with tags as labels only when you list
  them, percentiles and min, max, avg and sum for timers, counters as
  per-second rates or per-interval counts (`counter_as`), and hard memory
  caps. If another StatsD server holds the port, the collector says so: pick
  another port.
- **`ethtool` collector:** the network driver's own counters (`ethtool -S`),
  such as the AWS ENA allowance counters (ENA 2.2.10 or later), read with an
  ioctl: no command and no network call.
- **`aws` collector:** CloudWatch metrics of this instance and its EBS
  volumes (burst balance, status checks, volume status), with the instance's
  own role; no AWS keys anywhere. The role needs `cloudwatch:GetMetricData`,
  `ec2:DescribeVolumes` and `ec2:DescribeVolumeStatus`. About $0.09 per
  metric a month at the default 300 s, billed to your AWS account. Webalert
  asks only about this instance and its volumes, plus literal dimension
  values you list in agent.yaml (`remote_config.aws_dimensions`, for example
  an Auto Scaling group name).
- **Two new allow words**, `statsd` and `aws`, for monitoring from
  Webalert. They are never on by default: run `sudo webalert-agent config
  allow CODE` again with a code that includes them. A word the agent does
  not know is still an error that names it and lists the known words.
  Each report also lists the collector types, keys and allow words this
  agent accepts, so Webalert only offers what it can read.
- **Upgrading from an install before 0.7.1:** the upgrade comments out
  `interval: 30s` in agent.yaml when it is exactly that line (the old
  installer's default), so the agent follows the 15-second interval
  Webalert suggests. It prints that it did; any other interval you set
  stays.
- **Labels:** a quantile series always keeps its `quantile` label (before,
  a series with many labels could merge p50, p95 and p99), and label names
  Webalert would refuse are left out.
- **Before downgrading** to an older version, run `config allow` again
  without `statsd` and `aws`, and remove `aws_dimensions` and any 0.8.0
  collector keys (`extra_counters`, `counter_as`, the new collector types)
  from agent.yaml: older agents refuse to start on them.

## Uninstall

```sh
sudo webalert-agent-uninstall
```

It tells Webalert the server is going away (so nobody is alerted that it
stopped reporting), then removes the service, the binary, `/etc/webalert`,
`/var/lib/webalert-agent` and the `webalert-agent` user. The server's history
stays in Webalert until you delete it there.

## Questions and problems

Email support@web-alert.io. Please do not open issues here for security problems: email them instead.
