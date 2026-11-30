# Usage metering

`kestrel-meterd` records, per user, what they consume, as hourly records in an append-only, hash-chained ledger that billing can be built on later, and makes it observable (Prometheus). Every user sees their own usage in the portal; administrators see everybody's. **Pricing and invoicing are not part of it**: what ships is a trustworthy stream of usage records with a documented schema. Everything stays on the machine; nothing is sent anywhere.

> **Tested status.** Unit tests against fakes, and a virtual machine test without a GPU with two users (179 checks passed, e.g. a 90-second session was recorded as 94.2 seconds with a 5-second sampling interval in that test). **Not tested:** a real GPU (the `nvidia-smi pmon` parsing is tested against canned output; NVENC attribution is arithmetic), real network rates, the browser counters against a real browser, long-term accuracy over days, clock steps and power loss on real hardware, many users, and billing correctness (no billing logic exists).

## What is metered

The daemon samples every 30 seconds (a few file reads, a local Docker call, every 5 minutes a `zfs list`, every minute a look at the journal; it runs at low priority with `CPUQuota=25%` and `MemoryMax=256M`). Kinds with a quantity of zero are not written.

| Kind | Unit | What |
|---|---|---|
| `session_seconds`, `session_starts`, `sessions_concurrent_max` | s, count | streaming time per app, client (`moonlight` or `browser`), resolution class and fps |
| `stream_seconds`, `stream_egress_bytes` | s, B | browser streams: seconds attached and media bytes sent |
| `gpu_encoder_seconds` | s | NVENC seconds: the session seconds while the video path is `nvenc` (attribution by the known mapping one session = one encoder session; the driver's count is the cross-check) |
| `cpu_seconds`, `container_seconds`, `mem_byte_seconds`, `mem_peak_bytes` | s, byte*s, B | CPU and memory of the session containers (`scope=session`) and of the user's login slice (`scope=login`) |
| `gpu_util_seconds`, `gpu_mem_byte_seconds`, `gpu_mem_peak_bytes` | s, byte*s, B | GPU utilisation and memory per container (an estimate of the driver's last second) |
| `net_rx_bytes`, `net_tx_bytes` | B | container network traffic |
| `storage_used_byte_seconds`, `storage_referenced_byte_seconds`, `storage_used_bytes_max`, `storage_quota_bytes` | byte*s, B | ZFS use of the home and games datasets |
| `logins_ok`, `logins_failed` | count | per method: console, portal, SSO (the name typed at a failed login is never kept) |
| `meter_observed_seconds` | s | machine-wide: how long the meter was sampling, so a consumer sees gaps |

When a session ends, a `session_record` is written (start, end, credited seconds, app, client type, size, fps, encoder path, number of attaches). **Without a GPU nothing GPU-related is written** and `nvidia-smi` is never run. Containers and sessions are matched to users through the streaming server's client binding (root-owned state), never through a name the user chose.

## Where things are

| What | Where |
|---|---|
| Daemon and admin tool | `/usr/sbin/kestrel-meterd`, `0750 root:kestrel-admin`; `/usr/sbin/kestrel-meter` is the admin command |
| Unit | `kestrel-meterd.service`, enabled |
| Configuration | `/etc/kestrel/meter.toml` (commented defaults), `/etc/kestrel/meter.token` (optional, for TCP) |
| Ledger and state | `/var/lib/kestrel-meter/` (`0700 root`): monthly `records-YYYY-MM.jsonl`, `state.json`, `samples/` |
| Sockets (root only, `0600`) | `/run/kestrel-meter/control.sock`, `/run/kestrel-meter/metrics.sock` |
| Examples | `/usr/share/kestrel/metering/grafana-dashboard.json`, `/usr/share/kestrel/metering/prometheus-scrape.yml` |

No port is opened. Optional TCP metrics are off by default (`[metrics] listen = ":9199"` and a bearer token; **no firewall rule is shipped**; plain HTTP, so keep it on a trusted network or behind a TLS proxy). The ledger follows the boot environment, so a failed trial boot loses what that boot recorded.

## Configuration

`/etc/kestrel/meter.toml`, all keys optional; `sudo kestrel-meter check` validates and prints what is in effect; restart the service to apply.

| Key | Default | Meaning |
|---|---|---|
| `[meter] interval` | `30s` | sampling interval, 1 s to 5 min |
| `storage_interval`, `login_interval` | `5m`, `60s` | how often ZFS and the journal are read |
| `max_gap` | 3 x interval | the longest stretch a sample is credited for |
| `period` | `1h` | length of a record (do not change on a ledger in use) |
| `ledger_dir` | `/var/lib/kestrel-meter` | |
| `[retention] samples_days` | 14 | raw samples and login events in them |
| `records_days` | 400 | the ledger (whole months go when the whole month is older; at least 31) |
| `[metrics] unix_socket`, `listen`, `token_file` | the socket above, none, `/etc/kestrel/meter.token` | the TCP listener does not start without a valid token file (root only, one line of 16+ characters) |
| `[export] spool_dir`, `hook_command` | none | the billing hook, below |

## Commands

All need root (`sudo`); members of `kestrel-admin` can run them.

```
sudo kestrel-meter report [--period today|7d|30d] [--user NAME] [--json]
sudo kestrel-meter export [--from T] [--to T] [--user NAME] [--type usage|sessions|all] [--format json|jsonl|csv] [--chain]
sudo kestrel-meter verify          check the hash chain, print the head
sudo kestrel-meter metrics         the Prometheus text
sudo kestrel-meter status | tick | check
sudo systemctl stop kestrel-meterd; sudo kestrel-meter purge-user [--anonymize] NAME
```

`T` is `2026-10-01`, `2026-10-01T14:00:00Z`, or a time back from now (`7d`, `36h`). **`export` is idempotent**: two runs over the same range give the same bytes, and a consumer drops records it already has by their stable `id`.

## Portal

- **My usage** (`/usage`): today, last 7 and 30 days per kind and app, what runs now, the last sessions, storage against quota, login counts. A user sees only their own account's usage.
- **Usage** (`/admin/usage`, administrators): every user with the main totals for a period, and **Download CSV**. Cells that start with `=`, `+`, `-` or the at sign are neutralised against spreadsheet formula injection.
- "Today" starts at local midnight; 7 and 30 days are rolling. The pages include the period that is still open, so they run ahead of the ledger by up to an hour.

## Prometheus and Grafana

The endpoint is Prometheus text. By default it is a **Unix socket only root can open**; there is deliberately no unauthenticated TCP listener (on a shared machine any local user could read everybody's usage from 127.0.0.1). For a Prometheus elsewhere, create a token, set `listen`, and open the port for your Prometheus only; the shipped `prometheus-scrape.yml` has the exact steps, the scrape job and alert rules.

## Retention and personal data

**The records are personal data** (who used what, when, with logins and timestamps) under the GDPR and similar laws. This is a technical description, not legal advice: decide the purposes and legal bases, tell your users, and set the retention accordingly.

- The meter never records passwords, tokens, keys, the names typed at failed logins, file names or what a session shows, and it writes no client address to the ledger or raw samples.
- **Access and portability:** `sudo kestrel-meter export --user NAME --type all --format json`.
- **Erasure:** `sudo systemctl stop kestrel-meterd; sudo kestrel-meter purge-user NAME; sudo systemctl start kestrel-meterd` removes the user's records, session records, raw-sample lines and state entries, and **re-chains the ledger** (a head hash you stored earlier no longer matches; the Prometheus series are yours to delete). `--anonymize` replaces user and uid instead; that is pseudonymisation at best. An account that still exists is metered again from the next sample, so delete or lock it first. Backups and exports you made elsewhere are not touched.
- A deleted account's records stay under the old name and uid until you purge or the retention removes them.

## Building billing on it

Everything a biller needs is in the ledger: a stable schema, ids, the account at the time, exact periods, units and aggregation rules, and flags saying where a figure is less exact.

1. **Pull:** `kestrel-meter export --from <last end> --format jsonl`, then drop records whose `id` you have.
2. **Push (off by default):** `[export] spool_dir` writes every batch of closed records as a file for your consumer to take, or `hook_command` is run with the file as its last argument (no shell, 30 s, not retried). The unit's sandbox has to allow the directory.
3. **Rating** is not provided.
4. **Reconciliation:** run `verify` before every export and keep the head hash with every invoice run.

## Security

The meter's ledger directory is root-only; the portal path is bound to the signed-in account (no way to name another user); the control socket checks the caller's uid; the hash chain shows changes, deletions and insertions in the middle (truncation of the tail is only detectable with an externally kept head hash). The daemon runs as root without capabilities in a sandbox that writes only its two directories (systemd rates its exposure 2.3, "OK").

## Limits

- **Moonlight stream egress is not metered per user**: the streaming server sends video and audio from its own process, so per-container counters see only an app's own traffic. The browser path is metered.
- NVENC use is attributed, not measured per user; GPU utilisation is a sample, so an estimate.
- A session is only as exact as the sampling interval; bitrate is not known for Moonlight sessions.
- Container usage in the last interval before a container disappears is lost.
- Records are UTC hours; "today" in the portal is local midnight.
- Who may run an app is a matter of roles, which the meter does not look at: it measures what runs.
