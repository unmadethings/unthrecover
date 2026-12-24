# Changelog

All notable changes are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning: [SemVer](https://semver.org/).

## [Unreleased]

## [0.6.1-beta] — 2026-12-24 — security update

### Security
- Built with Go 1.26.12, which fixes two denial-of-service issues in the standard library's
  `net/http` (GO-2026-7051: IDNA processing; GO-2026-7052: trailers). No other changes; servers
  connected to Unth Recover Cloud can install it with the Update button on the Servers page.

## [0.6.0-beta] — 2026-11-16 — one-click backups from Unth Recover Cloud

### Added
- `source.container`: a job can name a PostgreSQL container on this server instead of host and
  password. unth reads its address, `POSTGRES_USER`, `POSTGRES_DB` and `POSTGRES_PASSWORD` from
  Docker at every run; the password stays in memory on the server. The restore test uses the
  container's image unless one is set.
- Agent: reports the PostgreSQL containers it finds (never passwords) so the cloud can offer
  "Back up now"; accepts "update" requests from the cloud.
- `unth self-update` and `unth-update.path`/`unth-update.service` (in the .deb/.rpm): install a
  newer official release (checksum-verified; never older or equal) when the agent asks for it.

### Changed
- Release binaries embed the project's Google OAuth client and the folder picker key, so
  "Connect Google Drive" and "Choose folder…" work without setting `UNTH_GOOGLE_*` yourself.

### Fixed
- Opening a new data directory from several processes at once could fail with "database is
  locked" (SQLite WAL switch); it is retried now.

## [0.5.0-beta] — 2026-11-12 — dated copy folders, Drive folder picker, Drive from the cloud

### Changed
- Offsite copies are stored in readable dated folders, by month:
  `<prefix>/<job>/2026-11/2026-11-11 17.30/` (`-2`, `-3` for backups in the same minute),
  in `offsite.time_zone` (new, IANA name; default: the server's time zone). Copies are
  identified by their signed `copy.json`, not by the folder name. Copies made by earlier
  versions (`<prefix>/<job>/<backup-id>/`) stay readable, checkable and fetchable.
- Google Drive: folders emptied by offsite retention are removed.

### Added
- Google Drive: **Choose folder…** in Settings → Connections opens Google's folder picker
  (also shared drives); only the picked folder is shared with unth (`drive.file`). A picked
  folder that disappears fails loudly instead of falling back. Needs `UNTH_GOOGLE_API_KEY`
  (built into release binaries). On shared drives retention moves copies to the trash when
  deleting is not allowed.
- Agent: managed jobs can copy to a Google Drive connected in Unth Recover Cloud (offsite
  type `gdrive`). The control plane keeps the connection and hands the agent short-lived
  access tokens for its folder (`POST /api/agent/v1/drive-token`); copies are encrypted with
  the agent's own key as before.
- `pkg/fakegoogle`: the fake of Google's OAuth and Drive APIs is importable for tests.
- Agent protocol: `Job.time_zone` from the control plane names dated folders (older agents
  ignore it).

## [0.4.0-beta] — 2026-11-11 — Google Drive, Unth Recover Cloud agent, security fix

### Added
- **Connect Google Drive in the panel** (Settings → Connections): Google's own sign-in and consent
  page in the browser; each user connects their own Drive; scope `drive.file` (unth sees only its
  own files, folder "Unth Recover Backups"); OAuth with PKCE; token stays on the server (0600),
  revoked on Disconnect. New offsite type `gdrive` (`connection: gdrive`) with native Drive API
  support (resumable uploads) — no rclone needed. A new machine reuses the existing folder.
- `unth agent enroll|run|status`: connects a server to Unth Recover Cloud (or another control
  plane) — signed outbound-only protocol (`pkg/agentproto`), managed jobs with secrets encrypted to
  the server's key, local schedule during outages, Run/Verify now commands, summaries only.
  `unth-agent.service` in the packages. docs/AGENT.md.
- Release builds embed the project's Google OAuth client; `UNTH_GOOGLE_CLIENT_ID/_SECRET` and
  `UNTH_GOOGLE_REDIRECT_URL` for own clients.

### Security
- Built with Go 1.26.11: fixes GO-2026-6859 (HTTP/1 server crash through a `MaxBytesReader`
  header race in `net/http`), which affected `unth serve`.

## [0.3.0-beta] — 2026-11-10 — offsite copies, Coolify/Dokploy, .rpm, Compose

### Added
- `.rpm` packages (Fedora, RHEL, Rocky, AlmaLinux), built with nfpm; tested on Rocky Linux 9 and
  Fedora 41.
- `compose.yaml` release asset (scheduler + panel), pinned to the release image.
- `unth schedule --at HH:MM | --every DUR`: built-in scheduler for containers.
- `unth serve --behind-proxy`: plain HTTP inside a container when a reverse proxy terminates TLS;
  the session cookie is Secure when the proxy reports HTTPS.
- Offsite copies (`offsite:`): S3-compatible storage (AWS S3, Google Cloud Storage, R2, B2,
  MinIO, …) and rclone remotes (Google Drive, OneDrive, Dropbox, SFTP, …). `unth run` copies
  every VERIFIED backup, encrypted with age while streaming, signs `copy.json` with Ed25519,
  downloads the copy again and proves it (`REMOTE_VERIFIED`) before any pruning; exit code 5
  when the copy fails. Offsite retention (`offsite.retention`).
- `unth keys generate`; `unth offsite list|check|push|fetch|prune`; `fetch` is the
  disaster-recovery path (import on a new machine, then `unth verify`).
- Panel: offsite copies on the overview and per backup.
- `compose.yaml` mounts `./keys` and `./rclone` for offsite keys and the rclone configuration.
- `unth discover jobs [--write-dir]`: finds PostgreSQL containers, recognizes Coolify, Dokploy and
  Docker Compose, and writes ready-to-review jobs (same image for the restore test, network to
  join); passwords are never read. docs/COOLIFY_DOKPLOY.md.
- Container image includes rclone 1.75.2 (pinned by SHA-256); `scripts/install-rclone.sh`.

### Changed
- Metadata schema version 2 (table `offsite_copies`); upgraded automatically.

## [0.2.0-alpha] — 2026-11-10 — M1 (Self-hosted Community Edition) + M2 web panel preview

### Added
- `unth run`: scheduled job = per-job lock → backup → verify → retention → notify; exit code 4
  when the job succeeded but a notification failed.
- `unth prune` and `retention:` (`keep_last`, `keep_daily`, `keep_weekly`, `max_age`); the newest
  VERIFIED backup and backups under verification are never expired; status `EXPIRED`.
- Notifications: generic webhook (JSON, optional HMAC-SHA256 signature) and Slack-compatible;
  URLs/secrets only from environment variables, https required (loopback http allowed),
  redirects not followed.
- Docker volume backups (`unth backup volume`, `type: docker-volume`): consistency `offline`
  (refuse with running writers) or `stop` (stop/restart exactly the mounting containers,
  audited); archive via never-started helper containers; per-file manifest; verification by
  restore into a new isolated volume and full file comparison; unsafe archives rejected.
- systemd service/timer templates (hardened) and a cron example; docs/SCHEDULING.md.
- Web management panel (M2): `unth serve` with token login, HttpOnly/SameSite=Strict sessions,
  CSRF header, login rate limiting, strict CSP; TLS required for non-loopback listening. Views:
  overview (workloads, last verified recovery, 30-day success rate, storage, avg. test restore),
  backups with the CREATED → INTEGRITY CHECKED → RESTORE TESTED → VERIFIED pipeline, run reports
  with failure reason and suggested fix, "Verify now", activity log, settings. React + TypeScript +
  Vite, embedded in the binary.
- Packaging: `.deb` (systemd units, `unth` user), container image built from release binaries
  (unth attaches itself to sandbox networks: `UNTH_SANDBOX_JOIN`).
- Version-matched PostgreSQL client tools: unth uses `pg_dump`/`pg_restore` of the source
  server's major from standard per-version directories (override: `UNTH_PG_BINDIR`). Fixes
  restores failing with `unrecognized configuration parameter "transaction_timeout"` when
  client tools 17 were used for PostgreSQL ≤ 16 sources (found by the new container test).
- User interview kit (docs/research/KULLANICI_GORUSMELERI.md).
- `scripts/install.sh`: downloads a release binary + SHA256SUMS, verifies, smoke-runs and
  installs atomically; refuses mismatches, missing entries, invalid versions and plain http.
- CI: PostgreSQL 12–17 integration matrix; disk-full test runs on CI; installer tests.

## [0.1.0-alpha] — draft (M0: PostgreSQL recovery proof)

### Added
- `unth` CLI: `version`, `doctor`, `discover docker|postgres`, `backup postgres|list|show`,
  `verify`, `report`, `cleanup`, `audit list`; text and JSON output; documented exit codes.
- Snapshot-consistent PostgreSQL logical backups (`pg_export_snapshot` + `pg_dump --snapshot`),
  SHA-256, manifest, private temp files, cleanup on failure, free-space pre-flight.
- Recovery verification engine: real restore into a fresh isolated container (internal
  network, dropped capabilities, resource limits), 10 mandatory steps, data/schema/constraint/
  sequence/assertion comparison, label-scoped cleanup; `VERIFIED` only via `Decide()`.
- JSON/text reports with verification scope and RTO/RPO caveats.
- SQLite metadata with versioned migrations and an audit trail.
- Interrupted-operation recovery (`unth cleanup`).
- Unit tests, Docker integration suite covering the 14 M0 acceptance scenarios, CI and release workflows.

### Known limitations
- Linux only; tested with PostgreSQL 12–17 (CI matrix) and Docker Engine 28/29.
- No encryption, no signatures, no remote storage, no scheduling/retention.
- Roles/ownership/privileges are not verified.
- Not production-ready.
