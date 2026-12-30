# Actomasto

Project recommendations, personal briefings, and Mastodon drafts from your development activity. Actomasto does not publish posts.

## Quick reference

Run these commands in an installed environment. From a checkout, prefix them with
`uv run --locked` (for example, `uv run --locked actomasto suggest`).

| I want to… | Command |
| --- | --- |
| Find a project to work on | `actomasto suggest` |
| Review yesterday | `actomasto briefing run daily` |
| Review the past week | `actomasto briefing run weekly` |
| Pick up a specific project | `actomasto briefing run reentry --project my-project` |
| See Mastodon drafts | `actomasto list` |
| Read a draft and its evidence | `actomasto show ID --evidence` |
| Check draft collection | `actomasto status` |
| Pause / resume draft collection | `actomasto off` / `actomasto on` |

## Project suggestions

```sh
actomasto suggest
actomasto suggest --json
actomasto suggest --dry-run
```

Suggests up to three existing projects, each with a reason to work on it and a
next action. Recent work and dormant projects can both qualify. Recorded unfinished
work is preferred; project context can also support a clearly labelled new idea.
Age alone is not a reason to recommend a project, and new ideas are not presented
as your recorded plans.

Uses the [briefing configuration](#briefing-configuration), with bounded recent
Git/conversation history and current working-tree/planning context. It prints
locally and never sends email. `--json` includes the archived result and supporting
evidence; `--dry-run` shows filtered local evidence without calling the model or
writing an archive, and works with hosted processing disabled.

One result is archived per local day. Repeating the command reuses that result
without another model request. Suggestions share the briefing model budget.

## Personal briefings

| Mode | Contents |
| --- | --- |
| `daily` | Previous local calendar day, plus up to two projects worth reopening |
| `weekly` | Seven complete local days, decisions, and work worth reopening |
| `reentry` | One project's last recorded work, decisions, and a supported next action |

```sh
actomasto briefing run daily
actomasto briefing run weekly
actomasto briefing run reentry --project my-project
actomasto briefing run daily --send
actomasto briefing run daily --dry-run
actomasto briefing status
actomasto briefing show daily-2026-09-24
```

- Without `--send`, reports are printed and archived only.
- `--json` returns the complete archived result. `--dry-run` collects local
  evidence only and cannot be combined with `--send`.
- `--project` accepts a name or canonical ID such as
  `git:github.com/owner/repository`; ambiguous names fail.
- `--date YYYY-MM-DD` selects the delivery date, not the recap date. Daily and
  weekly history remains bounded by the live collection window.
- Repeated runs reuse the same mode/date/project archive. Configuration changes
  invalidate reuse. Failed or uncertain generation and delivery attempts are not
  automatically retried; inspect `briefing status` before recovery.
- Daily/weekly collection prioritizes conversations overlapping the recap window
  before older context, within the same read bounds. Git metadata budgets prefer
  recent distinct facts over duplicate worktree history.
- An unreadable or unsupported conversation source excludes that original, not
  every conversation from its harness. Coverage lists the source error codes;
  protocol, enrollment and stale-inventory failures still exclude the affected
  harness. Unsupported originals are not reinterpreted, and incomplete coverage
  is not evidence of inactivity. Draft collection retains its stricter behavior.

### Email and scheduling

Configure Mailgun, then check transport before enabling scheduled delivery:

```sh
actomasto briefing test-delivery     # Mailgun test mode; no email delivered
actomasto briefing service install
actomasto briefing service disable
```

Installed timers send **daily at 06:00** and **Monday at 06:15**, in the configured
timezone. They skip missed runs while the machine is asleep/offline. Keep the
checkout and its virtual environment available; reinstall after moving them.
Mailgun acceptance does not guarantee inbox delivery.

**`actomasto off` pauses drafts, not briefings or suggestions.** Disable briefing
timers with `briefing service disable`; set `hosted_processing` to `false` to
also prohibit manual model requests. To cancel an in-flight scheduled report,
stop its `actomasto-briefing-daily.service` or `actomasto-briefing-weekly.service`
with `systemctl --user stop`.

## Setup

Requires Linux, Python 3.12+, uv, and Git. Background services additionally use
systemd; conversation sources require the maintained
[audiodude/funes](https://github.com/audiodude/funes) fork with source protocol 1.

```sh
uv sync --locked
```

### Briefing configuration

Create `~/.config/actomasto/briefings.json` (or
`$XDG_CONFIG_HOME/actomasto/briefings.json`):

```json
{
  "version": 1,
  "roots": ["/home/you/code"],
  "author_emails": ["you@example.com"],
  "timezone": "America/Los_Angeles",
  "hosted_processing": true,
  "monthly_usd": "5.00",
  "blocklist": {"repositories": [], "paths": [], "text": []}
}
```

Use your actual absolute project roots and Git author emails. Set configuration
directories to 0700 and credential/configuration files to 0600.
`hosted_processing: true` authorizes sending filtered evidence in this scope to
Anthropic. Filtering cannot guarantee confidentiality; review scope and
blocklists first.

Provide `ANTHROPIC_API_KEY` through the environment or
`~/.config/actomasto/briefing-credentials.env`, using `NAME=value` lines. The
existing collector's `credentials.env` can also supply the Anthropic key.
Never put keys in CLI arguments, JSON configuration, or the repository.

Optional configuration fields:

| Field | Use |
| --- | --- |
| `remote_hosts` | Read-only SSH discovery, e.g. `[{"name":"your-mac.local","root":"~/code"}]`; requires trusted host keys, remote Python 3 and Git |
| `inventory_db` | Absolute path to an existing code-inventory SQLite database, used for discovery context |
| `funes` | `{ "executable": "/absolute/funes", "corpus": "/absolute/corpus", "scope": "/absolute/enrollment.json" }` |
| `conversation_harnesses` | Explicitly opted-in subset of `["claude","codex","omp"]`; requires `funes` configuration and an independently refreshed corpus |
| `mailgun` | `{ "domain": "mail.example.com", "sender": "reports@example.com", "recipient": "you@example.com", "region": "US" }`; region is `US` or `EU` |

Remote collection uses Python's standard library; no Actomasto package or
`detect-secrets` installation is required on the remote host. Repository/path
exclusions run there before content reads, and full secret filtering runs locally
before evidence is used. Coverage distinguishes SSH failures, remote-command
failures, timeouts, and invalid or oversized responses.

Email additionally requires `MAILGUN_API_KEY` in the environment or private
`briefing-credentials.env`. Mailgun configuration is unnecessary for local
suggestions and report previews.

```sh
actomasto briefing validate
actomasto suggest --dry-run
actomasto suggest
```

Suggestions and briefings use Claude Haiku 4.5. Each generation reserves $0.10
against the monthly briefing budget, then charges known token usage; uncertain
usage retains the reservation. Archives and spending records are private files
under `~/.local/share/actomasto/briefings/` (or
`$XDG_DATA_HOME/actomasto/briefings/`).

### Mastodon draft collection

Draft collection uses separate configuration (`config.toml`) and controls.
Set up Funes enrollment and refresh first; see the
[installation guide](mastodon-activity-app-notes.md#installation-and-consent).

```sh
actomasto init --root /absolute/projects --author-email you@example.com \
  --funes-bin /absolute/funes --funes-corpus /absolute/local-corpus \
  --funes-scope /absolute/enrollment.json
actomasto config validate
actomasto config apply
actomasto service install
actomasto on
```

Setup starts disabled. Configure blocklists and provision `ANTHROPIC_API_KEY` in
the environment or private `~/.config/actomasto/credentials.env` before enabling.
`notify-send` enables desktop notifications.

Before model requests and after responses, draft generation rechecks only the
original conversation sources supporting the queued evidence. An unrelated active,
missing, or unsupported session does not block already-collected drafts. Supporting
originals still fail closed on revision changes, missing files, unsupported schemas,
stale inventory, or enrollment changes; collection itself retains harness-wide checks.
Source authorization is cleared on restart and invalidated by control/configuration
changes, independently of collection adapter health.

Older queued conversations acquire source IDs automatically through exact
session/message metadata matches. Collection times, expiry, retries, and existing
processing markers are preserved. Missing or ambiguous matches remain blocked;
the upgrade requests metadata only, never conversation text.

```sh
actomasto repos
actomasto list --limit 10
actomasto list --repo ID --since 2026-09-01T00:00:00Z
actomasto show ID --evidence --json
actomasto off
actomasto purge --repo ID           # prompts before deletion
actomasto purge --all
```

`purge` removes draft content, not briefing archives, original Git/conversation
history, Funes data, or spending/processing records.

## Maintenance

- **Update a checkout:** run `uv sync --locked`. If replacing the collector's
  checkout or Funes binary, stop `actomasto.service`, change only the intended
  settings in `config.toml`, run `config validate` and `config apply`, then
  `service install`. Do not use `off` merely to restart the process. Keep the
  checkout and `.venv` available for the installed unit.
- **Migrate v1 configuration:** stop the collector, run `config migrate` with the
  three explicit `--funes-bin`, `--funes-corpus`, and `--funes-scope` paths, then
  start the service. Do not rerun `init` or reset state.
- **Limit draft Git history:** add a `[git]` section with `since = "YYYY-MM-DD"` to
  `config.toml` and run `config apply`. The cutoff is inclusive midnight UTC by
  committer date; it does not affect conversations or import otherwise ineligible history.
- **Run tests:** `uv run --locked pytest -q`. Set `FUNES_TEST_BIN` to an absolute
  maintained-fork executable to include real Funes subprocess tests.

### October 2 stable 18.5.0 dependency refresh

The `update-stable1850` worktree starts from the installed upgrade commit
`6296305`, retaining its dependency refresh and all current-main
briefing activity-coverage and draft-source-health fixes. Pulling `origin main`
with `git pull --no-rebase origin main` was already up to date.
`uv lock --upgrade --refresh` resolves the existing 20 packages without
changing compatible dependency versions; constraints remain intentional.
`uv sync --locked` prepares the isolated `.venv` on Python 3.13.12.
See the [verification record](verification/dependencies-20261002-stable1850.json)
for worker full-suite/read-only CLI evidence and separately attributed
parent-observed release verification and activation.

During service cutover, use this checkout's `.venv/bin/actomasto` for the
collector and both daily/weekly briefing units; the briefing commands retain
their existing `--send` option. The independent `funes-source-refresh.service`
uses `~/.local/lib/funes-source/refresh-actomasto`, whose pinned Funes executable
must stay consistent with the collector and briefing configurations. Preparing
this environment does not rewrite units, restart services, post to Mastodon,
send email, or upload/publish any corpus.

The parent subsequently verified the final release Funes executable at revision
`d88337d51a9c58ba8952eeeecce374dc7427b97a`: all 430 tests passed in 10.96s.
It activated this checkout's collector and the immutable release Funes pin,
preserving corpus, scope, consent and schedules. The collector was active/running
with zero restarts, both briefing timers were waiting, and read-only status,
briefing validation and the local source refresh succeeded. No manual
email-sending oneshots were run. These activation observations are parent-reported,
distinct from the worker's isolated preparation and dev-binary tests.

### October 3 stable 18.6.0 dependency refresh

The `update-stable1860` worktree starts from `a9e4909` on
`update-stable1850`, preserving the installed stack's custom changes and the
current-main briefing and draft-source-health fixes. A fresh fetch followed by
`git pull --no-rebase origin main` was already up to date.
`uv lock --upgrade --refresh` resolves 20 packages within the existing
compatible constraints, and `uv sync --locked` prepares an isolated Python
3.13.12 environment. `uv build` creates the local source distribution and wheel.
See the [upgrade verification record](verification/dependencies-20261003-stable1860.json)
for the final Funes revision, test results, and isolated CLI smoke evidence.

The prepared CLI is `.worktrees/update-stable1860/.venv/bin/actomasto`.
There is no separate installed `actomasto` command on the user's PATH; service
units select the checkout's executable directly. Parent integration must replace
only executable paths in the collector and daily/weekly briefing units, and keep
the collector, briefing configuration, and local source-refresh wrapper pinned
to immutable Funes revision `3f4019407f76bea057910d2fd3651261c41e083a`,
installed at `~/.local/lib/funes-source/3f4019407f76bea057910d2fd3651261c41e083a/funes`.
Preserve corpus, scope, consent, schedules,
enabled state and history. Preparation does not modify service units or live
configuration, restart services, run email-sending oneshots, post to Mastodon,
or upload/publish any corpus or release artifacts.

### October 6 stable 18.7.0 dependency refresh

The `update-stable1870` worktree starts from `9db0dc2` on `update-stable1860`;
origin had no newer commits. `uv lock --upgrade --refresh` updates only
`iniconfig` (2.3.0 → 2.3.1); `uv sync --locked` and `uv build` succeed. All 430
tests pass against Funes `f158631a303e396440476b9f16b1c23fd9407620`, installed at
`~/.local/lib/funes-source/f158631a303e396440476b9f16b1c23fd9407620/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable1870/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261006-stable1870.json).
Development assisted by AI (Claude).

### October 8 stable 18.8.4 dependency refresh

The `update-stable1884` worktree starts from `c73f6c8` on `update-stable1870`;
origin had no newer commits. `uv lock --upgrade --refresh` resolves 20 packages
with no lock changes; `uv sync --locked` and `uv build` succeed. All 430 tests
pass against Funes `626a8b5ffaed2f00da5f066cdd4253310e67422f`, installed at
`~/.local/lib/funes-source/626a8b5ffaed2f00da5f066cdd4253310e67422f/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable1884/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261008-stable1884.json).
Development assisted by AI (Claude).

### October 9 stable 18.8.7 dependency refresh

The `update-stable1887` worktree starts from `16f0f20` on `update-stable1884`;
origin had no newer commits. `uv lock --upgrade --refresh` resolves 20 packages
with no lock changes; `uv sync --locked` and `uv build` succeed. All 430 tests
pass against Funes `2c02f637ebbb18cdaff789f0a377a7cbba4428d0`, installed at
`~/.local/lib/funes-source/2c02f637ebbb18cdaff789f0a377a7cbba4428d0/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable1887/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261009-stable1887.json).
Development assisted by AI (Claude).

### October 11 stable 18.9.1 dependency refresh

The `update-stable1891` worktree starts from `6aa6f96` on `update-stable1887`;
origin had no newer commits. `uv lock --upgrade --refresh` resolves 20 packages
with no lock changes; `uv sync --locked` and `uv build` succeed. All 430 tests
pass against Funes `976c897b2010f93f3793f2b1ca068d4526520376`, installed at
`~/.local/lib/funes-source/976c897b2010f93f3793f2b1ca068d4526520376/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable1891/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261011-stable1891.json).
Development assisted by AI (Claude).

### October 12 stable 18.10.1 dependency refresh

The `update-stable18101` worktree starts from `0e3fbd6` on `update-stable1891`;
origin had no newer commits. `uv lock --upgrade --refresh` resolves 20 packages
with no lock changes; `uv sync --locked` and `uv build` succeed. All 430 tests
pass against Funes `5a4a1bb84752fc2c45785f90b8d7c29fc172da32`, installed at
`~/.local/lib/funes-source/5a4a1bb84752fc2c45785f90b8d7c29fc172da32/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable18101/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261012-stable18101.json).
Development assisted by AI (Claude).

### October 12 collector CPU fix

The collector checks for logout before every git/Funes read, and each check
spawned two or more `loginctl` processes. That kept one core busy and stretched a
repository pass to hours, so passes ran back to back. The runtime now rechecks
logind at most once per second (`LOGIN_RECHECK_SECONDS`), so logout still
suspends collection within a second. Each repository path also read every
reachable commit object with its own `cat-file` process and re-extracted commits
another worktree of the same repository had already settled; commit objects are
now read in batches (`COMMIT_BATCH`) and seen commits are skipped before any
tree, blob or patch read. An `oh-my-pi` worktree path went from 91 s to 0.6 s.
The collector and briefing units run
`.worktrees/fix-login-check-cache/.venv/bin/actomasto`.
Development assisted by AI (Claude).

### October 14 stable 18.11.0 dependency refresh

The `update-stable18110` worktree starts from `5ba61cf` on `main`; origin had no
newer commits. `uv lock --upgrade --refresh` resolves 20 packages with no lock
changes; `uv sync --locked` and `uv build` succeed. All 434 tests pass against
Funes `3525066248b028b25339a67f1f178a88fc5d835f`, installed at
`~/.local/lib/funes-source/3525066248b028b25339a67f1f178a88fc5d835f/funes`.
That Funes merges upstream's anonymous Hub install id (`~/.funes/install-id`);
run tests with `DO_NOT_TRACK=1` so they do not mint one. The collector and
daily/weekly briefing units now run
`.worktrees/update-stable18110/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261014-stable18110.json).
Development assisted by AI (Claude).

### October 16 stable 18.11.3 dependency refresh

The `update-stable18113` worktree starts from `6e0bbd7` on `main`; origin had no
newer commits. `uv lock --upgrade --refresh` resolves 20 packages and moves
pluggy 1.6.0 → 1.7.0; `uv sync --locked` and `uv build` succeed. All 434 tests
pass against Funes `24c86af34d80ae0e89e9d069d54bafc05e8eae7d`, installed at
`~/.local/lib/funes-source/24c86af34d80ae0e89e9d069d54bafc05e8eae7d/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable18113/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261016-stable18113.json).
Development assisted by AI (Claude).

### October 18 stable 18.12.2 dependency refresh

The `update-stable18122` worktree starts from `885843b` on `main`; origin had no
newer commits. `uv lock --upgrade --refresh` resolves 20 packages and moves
certifi 2026.7.22 → 2026.10.18; `uv sync --locked` and `uv build` succeed. All
434 tests pass against Funes `c766de9d63c5dce94fc3b0db9aa24277e63165cf`,
installed at
`~/.local/lib/funes-source/c766de9d63c5dce94fc3b0db9aa24277e63165cf/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable18122/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261018-stable18122.json).
Development assisted by AI (Claude).

### October 20 stable 18.12.3 dependency refresh

The `update-stable18123` worktree starts from `2c22e9f` on `main`; origin had no
newer commits. `uv lock --upgrade --refresh` resolves 20 packages and moves
certifi 2026.10.18 → 2026.10.19; `uv sync --locked` and `uv build` succeed. All
434 tests pass against Funes `5172184da086fcafb8b06c53521f998ac372fc45` (upstream
dropped parquet/Hub trace indexing; Actomasto only uses `funes source`, which is
unchanged), installed at
`~/.local/lib/funes-source/5172184da086fcafb8b06c53521f998ac372fc45/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable18123/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261020-stable18123.json).
Development assisted by AI (Claude).

### October 21 stable 18.12.5 dependency refresh

The `update-stable18125` worktree starts from `6134904` on `main`; origin had no
newer commits. `uv lock --upgrade --refresh` resolves 20 packages with no
changes; `uv sync --locked` and `uv build` succeed. All 434 tests pass against
Funes `5ef3a33bf7d0927bec4e0289bd91edbafb76eddc` (upstream only bumped its
version; `funes source` is unchanged), installed at
`~/.local/lib/funes-source/5ef3a33bf7d0927bec4e0289bd91edbafb76eddc/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable18125/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261021-stable18125.json).
Development assisted by AI (Claude).

### October 21 stable 18.12.6 dependency refresh

The `update-stable18126` worktree starts from `e881aa2` (`update-stable18125`);
origin `main` had no newer commits. `uv lock --upgrade --refresh` resolves 20
packages with no changes; `uv sync --locked` and `uv build` succeed. All 434
tests pass against Funes `2b3ebec7de7fb996bccd54ea18c08bf314859a13` (dependency
refresh only; `funes source` is unchanged), installed at
`~/.local/lib/funes-source/2b3ebec7de7fb996bccd54ea18c08bf314859a13/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable18126/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261021-stable18126.json).
Development assisted by AI (Claude).

### October 26 stable 18.13.0 dependency refresh

The `update-stable18130` worktree starts from `25b6e41` (`main`, the 18.12.6
stack). `uv lock --upgrade --refresh` resolves 20 packages and updates only
`certifi` to 2026.10.23; `uv sync --locked` and `uv build` succeed. All 434
tests pass against Funes `afb3168ac92104271529fcb1fc29ce4700345363` (upstream
merge with the ModernBERT reranker; `funes source` is unchanged), installed at
`~/.local/lib/funes-source/afb3168ac92104271529fcb1fc29ce4700345363/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable18130/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261026-stable18130.json).
Development assisted by AI (Claude).

### October 28 stable 18.13.3 dependency refresh

The `update-stable18133` worktree starts from `fb3af99` (`update-stable18130`,
the installed 18.13.0 stack). `uv lock --upgrade --refresh` resolves 20
packages with no changes; `uv sync --locked` and `uv build` succeed. All 434
tests pass against Funes `2d2ec9c7c7981ac16f7d234def0b2e099e7e694a` (upstream
merge adding per-memory language counts; `funes source` is unchanged),
installed at
`~/.local/lib/funes-source/2d2ec9c7c7981ac16f7d234def0b2e099e7e694a/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable18133/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261028-stable18133.json).
Development assisted by AI (Claude).

### October 29 stable 18.14.0 dependency refresh

The `update-stable18140` worktree starts from `a93359b` (`update-stable18133`,
the installed 18.13.3 stack). `uv lock --upgrade --refresh` resolves 20
packages with no changes; `uv sync --locked` and `uv build` succeed. All 434
tests pass against Funes `ac03aff0f074821781e92188d040474b281915ba` (upstream
merge that reranks any recall pool larger than the hits; `funes source` is
unchanged), installed at
`~/.local/lib/funes-source/ac03aff0f074821781e92188d040474b281915ba/funes`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable18140/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261029-stable18140.json).
Development assisted by AI (Claude).

### November 2 stable 18.16.0 dependency refresh

The `update-stable18160` worktree starts from `344b951` (`update-stable18140`,
the installed 18.14.0 stack). `uv lock --upgrade --refresh` resolves 20
packages and moves anyio 4.15.1 -> 4.16.0; `uv sync --locked` and `uv build`
succeed. All 434 tests pass against Funes
`6ef39fd010fac3bf65164514d10aa8434ac85e0d` (upstream merge, dependency refresh,
and an OMP source normalizer that accepts OMP's per-entry `runtime` identity
and 18.16.0 child `session_init` fields), installed at
`~/.local/lib/funes-source/6ef39fd010fac3bf65164514d10aa8434ac85e0d/funes`. On
the same inventory snapshot, OMP sources rejected as `unknown_content_schema`
drop from 313 to 17 of 1039. The collector and daily/weekly briefing units now
run `.worktrees/update-stable18160/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261102-stable18160.json).
Development assisted by AI (Claude).

### November 6 stable 18.18.0 dependency refresh

The `update-stable18180` worktree starts from `7a078ab` (`update-stable18160`,
the installed 18.16.0 stack). `uv lock --upgrade --refresh` resolves 20
packages with no lock changes; `uv sync --locked` and `uv build` succeed. All
434 tests pass against Funes `cb23e95303f32b4e522f798b44da6169b18b0feb`
(upstream merge of huggingface/funes `31c2a0e` and a dependency refresh; OMP
18.18.0 only adds an optional `cacheRefresh` field to `model_usage` entries,
which the reader already accepts), installed at
`~/.local/lib/funes-source/cb23e95303f32b4e522f798b44da6169b18b0feb/funes`. On
the same inventory snapshot, OMP sources rejected as `unknown_content_schema`
stay at 18 of 1063 on both the 18.16.0 and new builds. The collector and
daily/weekly briefing units now run
`.worktrees/update-stable18180/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261106-stable18180.json).
Development assisted by AI (Claude).

### November 9 stable 18.18.6 dependency refresh

The `update-stable18186` worktree starts from `2419f8c` (`update-stable18180`,
the installed 18.18.0 stack). `uv lock --upgrade --refresh` resolves 20
packages with no lock changes; `uv sync --locked` and `uv build` succeed. All
434 tests pass against Funes `b0854901af2a8cfb272b883d6dda8183a0ff67bb`
(upstream merge of huggingface/funes `3cb43ed`, a reader fix accepting the
`parentIrc` field OMP 18.18.6 writes on parent IRC steers, and a dependency
refresh), installed at
`~/.local/lib/funes-source/b0854901af2a8cfb272b883d6dda8183a0ff67bb/funes`. On
the same inventory snapshot of 1077 OMP sources, the 18.18.0 and new builds
both report 980 complete, 79 `incomplete_turn` and 18 `unknown_content_schema`.
The collector and daily/weekly briefing units now run
`.worktrees/update-stable18186/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261109-stable18186.json).
Development assisted by AI (Claude).

### November 11 stable 18.18.9 dependency refresh

The `update-stable18189` worktree starts from `0294067` (`update-stable18186`,
the installed 18.18.6 stack). `uv lock --upgrade` resolves 20 packages with no
lock changes; `uv sync --frozen` and `uv build` succeed. All 434 tests pass
against Funes `ad07a496a27ea422f8488d2949131db2b83ba85d` (a dependency-only
refresh; OMP 18.18.7–18.18.9 add no persisted session fields), installed at
`~/.local/lib/funes-source/ad07a496a27ea422f8488d2949131db2b83ba85d/funes`. On
one copied inventory snapshot of 1,087 OMP sources, the 18.18.6 and new builds
report the same outcomes (19 `unknown_content_schema`). The collector and
daily/weekly briefing units now run
`.worktrees/update-stable18189/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261111-stable18189.json).
Development assisted by AI (Claude).

### November 12 stable 18.19.0 dependency refresh

The `update-stable18190` worktree starts from `e486ad4` (`update-stable18189`,
the installed 18.18.9 stack). `uv lock --upgrade` resolves 20 packages with no
lock changes; `uv sync --frozen` and `uv build` succeed. All 434 tests pass
against Funes `2152045a2c317ac7281369c1a8b4c221cdf8a11a` (upstream Funes main
`7250df3` merged; OMP 18.19.0 adds no persisted session fields), installed at
`~/.local/lib/funes-source/2152045a2c317ac7281369c1a8b4c221cdf8a11a/funes`. On
one copied inventory snapshot of 1,093 OMP sources, the 18.18.9 and new builds
report the same outcomes (19 `unknown_content_schema`). The collector and
daily/weekly briefing units now run
`.worktrees/update-stable18190/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261112-stable18190.json).
Development assisted by AI (Claude).

### November 12 stable 18.20.0 dependency refresh

The `update-stable18200` worktree starts from `02ce0dd` (`update-stable18190`,
the installed 18.19.0 stack). `uv lock --upgrade` resolves 20 packages with no
lock changes; `uv sync --frozen` and `uv build` succeed. All 434 tests pass
against Funes `d58f34e29971d1a09f7518d68aed685f38d30d78` (dependency refresh only; OMP 18.20.0 adds no persisted
session fields), installed at
`~/.local/lib/funes-source/d58f34e29971d1a09f7518d68aed685f38d30d78/funes`. On
one copied inventory snapshot of 1,100 OMP sources, the 18.19.0 and new builds
report the same outcomes (19 `unknown_content_schema`). The collector and
daily/weekly briefing units now run
`.worktrees/update-stable18200/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261112-stable18200.json).
Development assisted by AI (Claude).

### November 17 stable 18.22.1 dependency refresh

The `update-stable18221` worktree starts from `81e7cf2` (`update-stable18200`,
the installed 18.20.0 stack). `uv lock --upgrade` resolves 20 packages with no
lock changes; `uv sync --frozen` and `uv build` succeed. All 434 tests pass
against Funes `b4816cb91cabf00697fa867eb0d211129aed3d65` (upstream merge keeping
index-time redaction, plus a dependency refresh), installed at
`~/.local/lib/funes-source/b4816cb91cabf00697fa867eb0d211129aed3d65/funes`. On
one copied inventory snapshot of 1,210 OMP sources, the previous and new reader
report the same outcomes (29 `unknown_content_schema`). The collector and
daily/weekly briefing units now run
`.worktrees/update-stable18221/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build. See the
[verification record](verification/dependencies-20261117-stable18221.json).
Development assisted by AI (Claude).

### November 20 stable 19.0.1 dependency refresh

The `update-stable1901` worktree starts from `6f237e1` (`main`, the installed
18.22.1 stack). `uv lock --upgrade` resolves 20 packages with no lock changes;
`uv sync --frozen` and `uv build` succeed. All 434 tests pass against Funes
`fc3aac564e0ed94637cafe4c0183afc16a7b05ab` (dependency refresh only),
installed at
`~/.local/lib/funes-source/fc3aac564e0ed94637cafe4c0183afc16a7b05ab/funes`. On
one copied inventory snapshot of 1,284 OMP sources, the previous and new reader
report the same outcomes (29 `unknown_content_schema`). The collector and
daily/weekly briefing units now run
`.worktrees/update-stable1901/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as paused by the user before this refresh. See the
[verification record](verification/dependencies-20261120-stable1901.json).
Development assisted by AI (Claude).

### November 30 stable 19.4.0 dependency refresh

The `update-stable1940` worktree starts from `bcf252b` (`update-stable1901`,
the installed 19.0.1 stack). `uv lock --upgrade` updates certifi, charset-normalizer,
packaging and PyYAML within the existing constraints (20 packages); `uv sync
--frozen` and `uv build` succeed. All 434 tests pass against Funes
`07fa0e5e8d8f6be947292231efeb64e5e5f41b1e` (15 merged upstream commits plus a
dependency refresh), installed at
`~/.local/lib/funes-source/07fa0e5e8d8f6be947292231efeb64e5e5f41b1e/funes`. On
one copied inventory snapshot of 1,290 OMP sources, the previous and new reader
report the same outcomes (31 `unknown_content_schema`). The collector and
daily/weekly briefing units now run
`.worktrees/update-stable1940/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as the user asked. See the
[verification record](verification/dependencies-20261130-stable1940.json).
Development assisted by AI (Claude).

### December 2 stable 19.4.1 dependency refresh

The `update-stable1941` worktree starts from `4234ab6` (`update-stable1940`,
the installed 19.4.0 stack). `uv lock --upgrade` changes nothing (20
packages); `uv sync --frozen` and `uv build` succeed. All 434 tests pass
against Funes `2595b78e366ff282acba0ae20718017d4452c3fc` (17 merged upstream
commits, a dependency refresh, settled incomplete OMP receipts, and acceptance
of the OMP `requestId` and child `parentToolCallId` fields), installed at
`~/.local/lib/funes-source/2595b78e366ff282acba0ae20718017d4452c3fc/funes`. On
one copied inventory snapshot of 1,350 OMP sources, `unknown_content_schema`
drops from 79 to 31 and complete sources rise from 1,150 to 1,194. The
collector and daily/weekly briefing units now run
`.worktrees/update-stable1941/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as the user asked. See the
[verification record](verification/dependencies-20261202-stable1941.json).
Development assisted by AI (Claude).

### December 4 stable 19.4.4 dependency refresh

The `update-stable1944` worktree starts from `e42b5d4` (`update-stable1941`,
the installed 19.4.1 stack). `uv lock --upgrade` moves `idna` from 3.20 to
3.21 (20 packages); `uv sync --frozen` and `uv build` succeed. All 434 tests
pass against Funes `b5f249797c0c6021db523747970f3600e45cd375` (11 merged
upstream commits, a dependency refresh, and acceptance of the OMP 19.4.4
`richText`, `errorModelScoped`, `sampling_change` and child `memory` fields),
installed at
`~/.local/lib/funes-source/b5f249797c0c6021db523747970f3600e45cd375/funes`. On
one copied inventory snapshot of 1,370 OMP sources, the only 19.4.4 transcript
moves from `unknown_content_schema` to complete (33 to 32). The collector and
daily/weekly briefing units now run
`.worktrees/update-stable1944/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as the user asked. See the
[verification record](verification/dependencies-20261204-stable1944.json).
Development assisted by AI (Claude).

### December 7 stable 19.4.8 dependency refresh

The `update-stable1948` worktree starts from `bf092b8` (`update-stable1944`,
the installed 19.4.4 stack). `uv lock --upgrade` changes nothing (20
packages); `uv sync --frozen` and `uv build` succeed. All 434 tests pass
against Funes `63f415dfbe7beef3c9c98decddb7d563cc0ca7f4` (a dependency refresh
and acceptance of the OMP 19.4.8 child `skills`, `hiddenSkills` and
`taskEffortCeiling` fields), installed at
`~/.local/lib/funes-source/63f415dfbe7beef3c9c98decddb7d563cc0ca7f4/funes`. On
one copied inventory snapshot of 1,414 OMP sources both Funes builds report the
same outcomes. The collector and daily/weekly briefing units now run
`.worktrees/update-stable1948/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as the user asked. See the
[verification record](verification/dependencies-20261207-stable1948.json).
Development assisted by AI (Claude).

### December 10 stable 19.4.11 dependency refresh

The `update-stable19411` worktree starts from `8cdd7f2` (`update-stable1948`,
the installed 19.4.8 stack). `uv lock --upgrade` changes nothing (20
packages); `uv sync --frozen` and `uv build` succeed. All 434 tests pass
against Funes `8444d01b4b556e35474a034903722606af78ddb3` (17 merged upstream
commits, a dependency refresh and acceptance of the new OMP 19.4.11 child and
reply fields), installed at
`~/.local/lib/funes-source/8444d01b4b556e35474a034903722606af78ddb3/funes`. On
one copied inventory snapshot of 1,422 OMP sources both Funes builds report the
same outcomes. The collector and daily/weekly briefing units now run
`.worktrees/update-stable19411/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as the user asked. One manual source refresh
succeeded (1,459 sources). See the
[verification record](verification/dependencies-20261210-stable19411.json).
Development assisted by AI (Claude).

### December 11 stable 19.5.1 dependency refresh

The `update-stable1951` worktree starts from `ac8ee96` (`update-stable19411`,
the installed 19.4.11 stack). `uv lock --upgrade` moves `idna` 3.21 → 3.22
(20 packages); `uv sync --frozen` and `uv build` succeed. All 434 tests pass
against Funes `84c80f4ec57ed501c6d08e422b567d9868743227` (9 merged upstream
commits including lance 15, a dependency refresh and acceptance of the new
OMP 19.5.1 child `context`, `collapsedStub` and `refusalTimeline` fields),
installed at
`~/.local/lib/funes-source/84c80f4ec57ed501c6d08e422b567d9868743227/funes`. On
one copied inventory snapshot of 1,432 OMP sources both Funes builds report the
same outcomes; a real 19.5.1 subagent transcript is only readable by the new
build. The collector and daily/weekly briefing units now run
`.worktrees/update-stable1951/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as the user asked. One manual source refresh
succeeded (1,465 sources). See the
[verification record](verification/dependencies-20261211-stable1951.json).
Development assisted by AI (Claude).

### December 13 stable 19.6.0 dependency refresh

The `update-stable1960` worktree starts from `b06db0b` (`update-stable1951`,
the installed 19.5.1 stack). `uv lock --upgrade` changes nothing (20
packages); `uv sync --frozen` and `uv build` succeed. All 434 tests pass
against Funes `6d501a68cc5484095169ab2f2e93fcd047d3c270` (a dependency
refresh and acceptance of OMP 19.6.0 user `audio` and `video` content
blocks), installed at
`~/.local/lib/funes-source/6d501a68cc5484095169ab2f2e93fcd047d3c270/funes`. On
one copied inventory snapshot of 1,446 OMP sources both Funes builds report the
same outcomes; a real 19.6.0 transcript with audio and video is only readable
by the new build. The collector and daily/weekly briefing units now run
`.worktrees/update-stable1960/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as the user asked. One manual source refresh
succeeded (1,480 sources). See the
[verification record](verification/dependencies-20261213-stable1960.json).
Development assisted by AI (Claude).

### December 15 stable 19.7.0 dependency refresh

The `update-stable1970` worktree starts from `d2026ba` (`update-stable1960`,
the installed 19.6.0 stack). `uv lock --upgrade` moves PyYAML to 6.0.5 and
urllib3 to 2.8.1 (20 packages); `uv sync --frozen` and `uv build` succeed.
All 434 tests pass against Funes `b05427ffdfc9d46884604d6b697d54ee24ec3b58`
(a dependency refresh and acceptance of OMP 19.7.0 `model_preset` entries
and assistant `responsesToolControls`), installed at
`~/.local/lib/funes-source/b05427ffdfc9d46884604d6b697d54ee24ec3b58/funes`. On
one copied inventory snapshot of 1,456 OMP sources both Funes builds report the
same outcomes; a 19.7.0 transcript with a model preset and Responses tool
controls is only readable by the new build. The collector and daily/weekly
briefing units now run `.worktrees/update-stable1970/.venv/bin/actomasto`, and
`config.toml`, `briefings.json` and the source-refresh wrapper pin that Funes
build; the units stay stopped and disabled, as the user asked. One manual
source refresh succeeded (1,490 sources). See the
[verification record](verification/dependencies-20261215-stable1970.json).
Development assisted by AI (Claude).

### December 17 stable 19.8.1 dependency refresh

The `update-stable1981` worktree starts from `f6329ea` (`update-stable1970`,
the installed 19.7.0 stack; the interrupted 19.7.1 update changed nothing
here). `uv lock --upgrade` resolves the same 20 packages, so the lock is
unchanged; `uv sync --frozen` and `uv build` succeed. All 434 tests pass
against Funes `e361c0e4cc0760909b5e270e456080e544a83a7d` (the upstream `cuda`
backend merge and a lock refresh; OMP 19.8.x adds no session shapes),
installed at
`~/.local/lib/funes-source/e361c0e4cc0760909b5e270e456080e544a83a7d/funes`. On
one copied inventory snapshot of 1,472 OMP sources both Funes builds report the
same outcomes. The collector and daily/weekly briefing units now run
`.worktrees/update-stable1981/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as the user asked. One manual source refresh
succeeded (1,508 sources). See the
[verification record](verification/dependencies-20261217-stable1981.json).
Development assisted by AI (Claude).

### December 18 stable 19.8.2 dependency refresh

The `update-stable1982` worktree starts from `2f526b1` (`update-stable1981`,
the installed 19.8.1 stack). `uv lock --upgrade` resolves the same 20
packages, so the lock is unchanged; `uv sync --frozen` and `uv build` succeed.
All 434 tests pass against Funes `cbedec6b75e701dac1125759df9ffa74c4ddb57f`
(a lock refresh: cc 1.15.0), installed at
`~/.local/lib/funes-source/cbedec6b75e701dac1125759df9ffa74c4ddb57f/funes`.
OMP 19.8.2 adds one persisted shape, a `btw-inject` custom message for `/btw`
requests passed to the main agent; Funes reads it as complete and skips it like
other custom messages. On one copied inventory snapshot of 1,478 OMP sources
both Funes builds report the same outcomes. The collector and daily/weekly
briefing units now run `.worktrees/update-stable1982/.venv/bin/actomasto`, and
`config.toml`, `briefings.json` and the source-refresh wrapper pin that Funes
build; the units stay stopped and disabled, as the user asked. One manual
source refresh succeeded (1,514 sources). See the
[verification record](verification/dependencies-20261218-stable1982.json).
Development assisted by AI (Claude).

### December 22 stable 19.8.9 dependency refresh

The `update-stable1989` worktree starts from `6f699b5` (`update-stable1982`,
the installed 19.8.2 stack). `uv lock --upgrade` resolves 20 packages and
moves one (pygments 2.21.1); `uv sync --frozen` and `uv build` succeed. All
434 tests pass against Funes `222729b5f49921b317efb992d78384d78b2c68df` (a
lock refresh: rmcp 3.17.0, tokio 1.55.0 and nine other semver bumps),
installed at
`~/.local/lib/funes-source/222729b5f49921b317efb992d78384d78b2c68df/funes`.
OMP 19.8.9 adds no persisted entry, message or content types since 19.8.2. On
one copied inventory snapshot of 1,498 OMP sources both Funes builds report
the same outcomes. The collector and daily/weekly briefing units now run
`.worktrees/update-stable1989/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as the user asked. One manual source refresh
succeeded (1,535 sources). See the
[verification record](verification/dependencies-20261222-stable1989.json).
Development assisted by AI (Claude).

### December 24 stable 19.8.14 dependency refresh

The `update-stable19814` worktree starts from `814a2d8` (`update-stable1989`,
the installed 19.8.9 stack). `uv lock --upgrade` resolves 20 packages with no
changes; `uv sync --frozen` and `uv build` succeed. All 434 tests pass against
Funes `82692b9047fd07c50612597f50e7249d3e266fb6`, installed at
`~/.local/lib/funes-source/82692b9047fd07c50612597f50e7249d3e266fb6/funes`.
That build accepts transcript fields the previous one rejected: three added by
OMP 19.8.14 and two already written by 19.8.9. On one copied inventory snapshot
of 1,508 OMP sources, four rejected transcripts now read as complete and every
other outcome is unchanged. The collector and daily/weekly briefing units now
run `.worktrees/update-stable19814/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as the user asked. One manual source refresh
succeeded (1,543 sources). See the
[verification record](verification/dependencies-20261224-stable19814.json).
Development assisted by AI (Claude).

### December 30 stable 19.9.0 dependency refresh

The `update-stable1990` worktree starts from `2d44736` (`update-stable19814`,
the installed 19.8.14 stack). `uv lock --upgrade` moves anyio to 4.17.0;
`uv sync --frozen` and `uv build` succeed. All 434 tests pass against Funes
`bfe3b496fc56cea2c4385c5a29f2863edfdc9109`, installed at
`~/.local/lib/funes-source/bfe3b496fc56cea2c4385c5a29f2863edfdc9109/funes`.
That build accepts three transcript fields added by OMP 19.9.0 that the previous
one rejected. On one copied inventory snapshot of 1,517 OMP sources, every
outcome is unchanged. The collector and daily/weekly briefing units now run
`.worktrees/update-stable1990/.venv/bin/actomasto`, and `config.toml`,
`briefings.json` and the source-refresh wrapper pin that Funes build; the units
stay stopped and disabled, as the user asked. One manual source refresh
succeeded (1,552 sources). See the
[verification record](verification/dependencies-20261230-stable1990.json).
Development assisted by AI (Claude).

[Detailed operation and architecture](mastodon-activity-app-notes.md#14-running-the-implementation)
· [Funes integration](funes-integration-plan.md)
· [Verification records](verification/)

Development assisted by AI (OpenAI Codex).
