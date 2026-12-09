# werksfeer

Universal git worktree setup tool. Automatically provisions isolated development environments when creating git worktrees — copies env files, syncs build directories, manages per-worktree services, provisions databases, and runs setup commands.

Designed to run unattended for AI coding agents, but works great for humans too.

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/DefactoSoftware/werksfeer/main/install.sh | sh
```

For a local checkout under development:

```sh
git clone https://github.com/DefactoSoftware/werksfeer.git
./werksfeer/install.sh
```

When executed from a checkout, `install.sh` installs that local version. When
piped from the published URL, it downloads the matching files from `main`.

The installer keeps the executable on `PATH` and installs its service modules
under `${XDG_DATA_HOME:-~/.local/share}/werksfeer`.

## Quick start

1. Add a `.worktree.toml` to your project root (can be empty — defaults are auto-detected):

```sh
touch .worktree.toml
```

2. Set up werksfeer for your workflow (see [Setup](#setup) below).

3. Create a worktree — werksfeer runs automatically:

```sh
wt switch -c my-feature
```

```
[werksfeer] ==> Setting up worktree
[werksfeer] Copied .env
[werksfeer] Symlinked node_modules -> /path/to/main/node_modules
[werksfeer] Cloning myapp_development -> worktree_myapp_feature_branch_my_feature
[werksfeer] ==> Worktree setup complete!
```

## What it does

When a new worktree is created, werksfeer:

1. **Copies env files** (`.env`, `.envrc`, `.tool-versions`) from the main worktree
2. **Restores shared directories** (`node_modules`) from an exact clean revision, copying managed caches so worktrees cannot mutate them
3. **Copy-on-write clones build caches** (`_build`, `deps`, `priv/static`, etc.) from a clean, toolchain-compatible related revision
4. **Provisions PostgreSQL** by cloning databases on a shared server or starting a private cluster on a Unix socket
5. **Allocates a unique port and Redis database** per worktree, tracked in a registry
6. **Writes overrides** to a shared `.envrc` contract plus framework dotenv files where useful
7. **Runs framework setup** (dependencies, database preparation, migrations, and first-time seeds)

Everything is idempotent — safe to re-run. Private services are opt-in, so
existing repositories retain the shared-server cloning behavior.

Build and dependency caches are deliberately stricter than environment-file
copying. Werksfeer only copies them when both checkouts are clean, their
revisions share Git history, and their tracked toolchain declarations match.
This supports descendant and diverged feature branches while rejecting
unrelated histories. Mutable shared directories remain restricted to an exact
revision. For Elixir projects, source mtimes are copied only for files that are
Git-identical between the two revisions; changed and new worktree files keep
their newer times so Mix recompiles them and their dependents.
Relocation-sensitive CMake metadata is discarded. If the copied dev and test
dependencies pass Mix's read-only check, Werksfeer skips `mix deps.get`; the
normal compiler still performs its own lockfile, dependency, and staleness
checks.

### Managed dependency and build cache

The visible main checkout does not need to stay compiled or even remain on its
default branch. Werksfeer automatically maintains an independent cache clone
under
`${XDG_CACHE_HOME:-$HOME/.cache}/werksfeer/build-caches`. The clone follows the
remote default ref, uses the repository-pinned Mise/asdf toolchain, and keeps
ignored dependencies and build outputs between refreshes. It is a separate Git
repository, so it does not appear in `git worktree list` and warming it never
switches, fast-forwards, or writes generated files into the developer's main
checkout.

Warm or inspect it explicitly from the main checkout or any linked worktree:

```sh
werksfeer cache warm
werksfeer cache status
werksfeer cache clean
```

When a ready managed cache is compatible with a new worktree, Werksfeer prefers
it automatically. `_build`, `deps`, assets, and `node_modules` are copied using
copy-on-write when the filesystem supports it. `node_modules` is never
symlinked to the managed cache, so installs in a feature branch cannot corrupt
the source used by later worktrees.

Every worktree setup refreshes the cache before restoring its artifacts. The
first setup may therefore spend several minutes preparing the cache; later
setups normally only fetch and verify it. To disable automatic warming for a
repository or in an ignored local override:

```toml
[cache]
auto_warm = false
```

Automatic warming is enabled by default. A refresh failure only emits a warning
during worktree setup; Werksfeer falls back to a compatible main-checkout cache
or the framework's normal setup. Successful refreshes are incremental: unchanged
Node dependency inputs retain `node_modules`, while Mix, Bundler, and other
package managers validate their own artifacts. Databases are deliberately not
started, migrated, or included in this cache; private PostgreSQL uses its
separate seeded-template cache.

The cache may use several gigabytes for applications with multiple build
environments. Each repository has one cache that updates in place, rather than
one copy per commit. Werksfeer automatically removes caches that have not been
warmed or restored for 30 days. Set `cache.retention_days = 0` to disable this
housekeeping or choose another number of days. `werksfeer cache clean` safely
removes only the current repository's cache; the next warm recreates it.

The defaults warm Rails dependencies, Python dependencies, Node dependencies,
and both dev and test Elixir dependencies/builds. The configured
`hooks.post_dependencies` command also runs, which is the appropriate place for
asset builds. Repositories with different requirements can define a
cache-specific command that does not provision a database:

```toml
[cache]
# Auto-detected from origin/HEAD, then origin/main or origin/master.
# ref = "origin/main"
command = "make warm-cache"
```

Mix normally recompiles Elixir modules when a project moves to another absolute
path. Applications that intentionally reuse an `_build` cache between
worktrees should opt out of that path check for dev/test in `mix.exs`:

```elixir
elixirc_options: [check_cwd: Mix.env() == :prod]
```

Production keeps the default check in this example. Without this project
setting, the cache copy remains safe but does not avoid the relocation rebuild.

## Setup

### Git hooks

The included `post-checkout` hook triggers werksfeer automatically on worktree creation (via `wt switch -c` or `git worktree add`). It only activates for worktree creation (not regular branch checkouts) and only when `.worktree.toml` exists.

```sh
# Global — all repos (note: replaces per-repo hooks):
git config --global core.hooksPath ~/.local/share/werksfeer/hooks

# Single repo:
cp ~/.local/share/werksfeer/hooks/post-checkout .git/hooks/
```

### Claude Code (CLI)

Claude Code's `WorktreeCreate` hook replaces the default worktree creation, so the hook must create the worktree itself and print its path to stdout.

Add to `.claude/settings.json` (or `.claude/settings.local.json`):

```json
{
  "hooks": {
    "WorktreeCreate": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'set -e; NAME=$(cat | jq -r .name); DIR=\"$CLAUDE_PROJECT_DIR/.worktrees/$NAME\"; git worktree add \"$DIR\" --detach HEAD >&2; cd \"$DIR\" && werksfeer >&2; echo \"$DIR\"'"
          }
        ]
      }
    ],
    "WorktreeRemove": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'cat | jq -r .worktree_path | xargs werksfeer --cleanup'"
          }
        ]
      }
    ]
  }
}
```

The `WorktreeRemove` hook drops the worktree's cloned databases when the session ends. Note that Claude Code does not always fire this hook reliably (e.g. when the worktree directory is already deleted before the hook runs). Use `werksfeer --prune` periodically to catch any missed cleanups.

### Claude Desktop

Claude Desktop does **not** fire `WorktreeCreate` or `WorktreeRemove` hooks. Use the [git hooks](#git-hooks) approach instead, and run `werksfeer --prune` to clean up after worktrees are removed.

### Codex App

Create `.codex/setup.sh` in your project:

```sh
#!/usr/bin/env bash
werksfeer
```

Then select it as your Local Environment setup script in the Codex app settings.

### Cursor

Add to `.cursor/worktrees.json`:

```json
{
  "setup-worktree": [
    "werksfeer"
  ]
}
```

### WorkTrunk (`wt`)

We recommend [WorkTrunk](https://github.com/max-sixty/worktrunk) for managing worktrees. With git hooks configured, werksfeer runs automatically:

```sh
wt switch -c my-feature
```

To launch an AI agent in a new worktree:

```sh
wt switch -x claude -c feature-auth -- 'Add user authentication'
```

### Other agents / manual use

Run werksfeer after creating a worktree:

```sh
wt switch -c my-feature
werksfeer
```

Or with plain git:

```sh
git worktree add ../my-feature feature-branch
cd ../my-feature
werksfeer
```

If your agent supports post-worktree hooks or setup scripts, point them at `werksfeer`. It is idempotent and runs fully unattended.

### Cleanup on worktree removal

When a worktree is removed, `--cleanup` drops the databases werksfeer recorded for it and releases its port/redis allocation. You can run this manually from inside a worktree before deleting it, or pass a path. It works the same when the folder is already gone; see [Database names and the record](#database-names-and-the-record).

Most tools either lack removal hooks entirely (Cursor, Codex, Claude Desktop) or don't fire them reliably (Claude Code CLI). Use `werksfeer --prune` periodically to clean up orphaned databases and stale allocations from deleted worktrees — this is the most reliable approach.

```sh
# Clean up current worktree (drops DBs, releases port/redis)
werksfeer --cleanup

# Or specify a path
werksfeer --cleanup /path/to/worktree

# Also free the worktree's disk space (see below)
werksfeer --cleanup --purge /path/to/worktree

# Free the disk space of every worktree not used for 14 days
werksfeer --purge-idle 14

# Prune current project — drops orphaned DBs and stale allocations
werksfeer --prune

# Prune all registered projects
werksfeer --prune-all
```

#### Freeing disk space with `--purge`

Plain `--cleanup` never deletes files from the worktree. A worktree with a private PostgreSQL cluster keeps its data directory (often several GB), and its dependency and build directories stay too. Harnesses that archive a worktree without deleting its folder therefore keep all of that on disk.

`werksfeer --cleanup --purge [PATH]` does the normal cleanup and then deletes:

- the private PostgreSQL data directory (`[postgres] data_dir`, default `.pg_data`), once its cluster is stopped;
- the directories setup shares or copies: `[sync] symlink` and `[sync] copy_dirs`, or their defaults for the project type (for Elixir: `node_modules`, `_build`, `deps`, `priv/static`). Entries in `[sync] skip` are left alone.

It is careful about what it removes:

- It refuses the main checkout and changes nothing there. Only linked worktrees can be purged.
- A symlink is unlinked, never followed, so a `node_modules` shared with the main checkout stays intact. A symlinked data directory is refused.
- A directory that holds tracked files is kept, as is anything outside the worktree.
- Source files, `.envrc` and other configuration are not touched.

`werksfeer --purge [PATH]` deletes the same directories without the cleanup: the worktree keeps its port and, on a shared server, its databases. Its services must be stopped first.

`werksfeer --purge-idle [DAYS]` does that for every linked worktree of the current project that was not used for `DAYS` days (default 14). It needs no harness hook, so it suits a daily cron or launchd job, or a run by hand when the disk fills up. Werksfeer does not know about threads or pull requests, so "used" is what it can see itself: a checkout, commit or index update in the worktree, or its private cluster being stopped, within those days. A worktree whose cluster is running and the worktree the command runs from are always kept. Because a purge only removes what can be rebuilt, a wrong guess costs a setup run, never work. Removing the worktree itself stays the job of git or the harness.

Run `werksfeer` in the worktree to rebuild everything. If a purged worktree is used again without that, `werksfeer exec` (and `werksfeer services start`) restores the database from the pinned snapshot or a cached template, like setup does for a new worktree, and asks you to run `werksfeer` for the dependency and build directories and pending migrations. Without a snapshot or template it stops with an error that tells you to run `werksfeer`, instead of starting an empty cluster.

## Supported project types

| Type | Detected by | Symlinked | Copied | Setup command | Shared DB pattern |
|------|------------|-----------|--------|---------------|------------|
| Rails | `Gemfile` + `config/database.yml` | `node_modules` | `.bundle`, `tmp/cache` | `bundle install`, `db:prepare` | `{name}_development` / `{name}_test` |
| Elixir | `mix.exs` | `node_modules` | `_build`, `deps`, `priv/static` | dependency validation/fetch, `mix compile`, Node install, Ecto setup/migrate | `{name}_dev` / `{name}_test` |
| Python | `pyproject.toml` / `requirements.txt` | — | `.venv`, `__pycache__` | `uv sync` / `pip install` | — |
| Node | `package.json` | `node_modules` | `.next`, `.nuxt`, etc. | `npm ci` / `yarn` / `pnpm` / `bun` | — |

## Project setup

Your project needs to read the environment variables werksfeer sets (`PORT`, `DATABASE_NAME`, `TEST_DATABASE_NAME`, `REDIS_URL`, `REDIS_PORT`). See **[docs/project-setup.md](docs/project-setup.md)** for a step-by-step guide with examples for Rails and Elixir/Phoenix.

## Private PostgreSQL per worktree

Werksfeer can run one PostgreSQL server per linked worktree, with durable data
inside the checkout and no TCP listener. Enable the built-in provider:

```toml
[services]
enabled = ["postgres"]

[postgres]
required_extensions = ["citext", "pg_trgm", "pgcrypto", "vector"]

[database]
base_name = "myapp"
```

The provider uses a short, deterministic `/tmp/werksfeer-pg-...` Unix socket
because agent-managed worktree paths can exceed Unix socket path limits. Its
directory is owned by the current user with mode `0700`; PostgreSQL TCP
listening is disabled.

Application frameworks still own database creation, schema, migrations, and
seeds. Werksfeer invokes their normal commands: `bin/rails db:prepare` for
Rails and Ecto tasks for Phoenix. It manages the server process and writes
connection variables:

- libpq: `PGHOST`, `PGPORT`, `PGUSER`;
- framework-neutral: `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_USER`;
- Postgrex-specific convenience: `DATABASE_SOCKET_DIR`.

Lifecycle commands are shared across frameworks and agent harnesses:

```sh
werksfeer services start
werksfeer services stop
werksfeer services status
werksfeer services doctor
werksfeer services env
werksfeer postgres socket-dir
werksfeer postgres database-exists myapp_development
werksfeer postgres template-status
werksfeer exec bin/rails db:prepare
```

The generated `.envrc` starts configured services when a direnv-enabled shell
enters the worktree. `werksfeer exec COMMAND` does the same for non-interactive
agent and harness commands before loading the worktree environment. When a
repository declares tools in `.tool-versions`, setup and `werksfeer exec` prefer
Mise and fall back to asdf when only asdf is installed. Mise TOML files remain
Mise-specific. In either case, repository-pinned binaries take precedence over
system paths inherited from a GUI harness.

### Seeded template cache

Private PostgreSQL setup maintains a cold, content-addressed template cache
under `${XDG_CACHE_HOME:-$HOME/.cache}/werksfeer/postgres-templates`. A new
worktree clones the newest cached ancestor with identical committed seed inputs,
using copy-on-write on APFS and supported Linux filesystems, and then runs the
application's pending migrations.

The cache refresh is demand-driven rather than clock-driven:

1. the first worktree at the current remote default ref is prepared normally;
2. after setup succeeds, werksfeer stops its new cluster, snapshots it, and
   restarts it;
3. subsequent worktrees clone that immutable snapshot;
4. new migrations reuse and advance an older compatible snapshot;
5. changed seed inputs force one fresh seed before publishing a new snapshot.

Only a database newly created during unattended setup can be published, and
only when `HEAD` exactly matches the configured remote ref and the worktree is
clean. Existing developer databases, uncommitted changes, and feature-branch
commits are never cached. Three templates are kept by default. Inspect the
current selection with:

```sh
werksfeer postgres template-status
```

### Pinned snapshot

To start every new worktree from a specific database instead of fresh seeds,
for example a realistic development database on your shared server, pin a
snapshot:

```sh
# Dump a database from the shared server (bare name = default local server)
werksfeer postgres snapshot --from myapp_dev
werksfeer postgres snapshot --from "host=localhost port=5432 dbname=myapp_dev"

# Or freeze the current worktree's private cluster as it is
werksfeer postgres snapshot

# Stop using it
werksfeer postgres snapshot --clear
```

`--from` dumps the source with `pg_dump`, restores it as the development
database into a fresh cluster, and stores that stopped cluster under
`${XDG_CACHE_HOME:-$HOME/.cache}/werksfeer/postgres-snapshots`. New worktrees
copy it (copy-on-write where supported) before falling back to seeded
templates, then run pending migrations. Snapshots are never republished as
seeded templates. Re-run the command to refresh it; the previous snapshot is
replaced only after the new one is complete.

`werksfeer --cleanup` stops configured services before releasing allocations.
It keeps the data directory; add `--purge` to delete it as well (see
[Freeing disk space with `--purge`](#freeing-disk-space-with---purge)).
Set `WERKSFEER_POSTGRES=false` to opt out for one process, or `true` to run the
configured service from a main checkout.

For a persistent per-developer preference, ignore `.worktree.local.toml` and
create it in the main checkout:

```toml
[postgres]
enabled = false
```

The main checkout's local file applies to every linked worktree on that
machine. An optional `.worktree.local.toml` inside one worktree overrides the
main preference for that worktree. An explicit `WERKSFEER_POSTGRES` environment
variable has the highest precedence. When disabled, Werksfeer neither starts a
private cluster nor emits socket variables, so the application retains its
normal TCP database configuration. Disabled services also skip their tooling
and extension checks during `services doctor`.

## Port and Redis allocation

Each worktree gets a unique port, Redis port, and Redis database number, so you can run multiple worktrees simultaneously without conflicts.

- **Ports** are allocated sequentially starting from the base port + 1 (e.g. 3001, 3002, ... for Rails). Ports are globally unique across all projects.
- **Redis ports** are allocated sequentially starting from 6380. Each worktree runs its own Redis instance.
- **Redis databases** are allocated per-project from 1–15 for extra isolation.
- On a machine where only one range of ports is reachable from other machines (a shared dev server, say), set `WERKSFEER_PORT_RANGE=<first>-<last>`, for example `WERKSFEER_PORT_RANGE=7500-7579`. Every web port then comes from that range, ignoring `[port] base`. A newly assigned port is the lowest one in the range that is not in the registry. A worktree that already has a port in the range keeps it. A worktree whose port is outside the range gets a new port from the range on its next setup run, and Werksfeer logs the old and the new port. Redis ports and databases are not affected. When the range is full, setup stops with an error and changes nothing for that worktree. Free ports with `werksfeer --prune` or `werksfeer --cleanup`, or widen the range. The value must be `<first>-<last>` with both ends inside 1024-65535; any other value is an error too.
- Allocations are tracked in a registry at `~/.local/share/werksfeer/allocations` and released on `--cleanup` or `--prune`.

Your project needs to read the `PORT` environment variable for this to work. Examples:

**Rails** — `Procfile.dev`:
```
web: bin/rails server -p ${PORT:-3000}
redis: redis-server --port ${REDIS_PORT:-6379}
```

**Elixir** — `config/dev.exs`:
```elixir
config :myapp, MyAppWeb.Endpoint,
  http: [port: String.to_integer(System.get_env("PORT") || "4000")]
```

## Configuration

Create `.worktree.toml` in your project root. All settings are optional:

```toml
[database]
# Override base database name (default: lowercase directory name)
base_name = "myapp"
# Override suffixes
dev_suffix = "_development"
test_suffix = "_test"
# Connection to a shared PostgreSQL server (see "Shared server with a
# password"). A key you leave out keeps the environment's value.
# host = "localhost"
# port = 5432
# user = "agent"
# Keep the password in the ignored .worktree.local.toml instead:
# password = "..."

[services]
# Built-in lifecycle providers. Omit this section to keep shared DB cloning.
enabled = ["postgres"]

[postgres]
# Personal overrides can set this in ignored .worktree.local.toml.
# enabled = false
# Worktree-relative durable cluster path (default: .pg_data)
data_dir = ".pg_data"
# Short parent for Unix sockets (default: /tmp)
socket_root = "/tmp"
port = 5432
user = "postgres"
# Default libc collation/ctype; the cluster encoding remains UTF-8
locale = "en_US.UTF-8"
# Validate extension control files before initializing or starting the cluster
required_extensions = ["citext", "pg_trgm", "vector"]
# Seeded cold-cluster cache (defaults shown)
template_cache = true
# Auto-detected from origin/HEAD, then origin/main or origin/master
# template_ref = "origin/main"
template_retention = 3

[cache]
# Keep a private dependency/build cache at the remote default ref.
# Warming and compatible-cache reuse are automatic by default.
auto_warm = true
# Automatically remove caches unused for this many days; 0 disables pruning.
retention_days = 30
# ref = "origin/main"
# Optional full override; it should prepare dependencies/builds without a DB.
# command = "make warm-cache"

[port]
# Base port for the web server (default: 3000 for Rails/Node, 4000 for Elixir, 8000 for Python)
# Worktrees are allocated ports starting from base+1.
base = 3000

[redis]
# Base Redis URL (default: redis://localhost:6379 for Rails, empty for others)
# Each worktree gets a unique Redis port (starting from 6380) and database number.
url = "redis://localhost:6379"

[sync]
# Override directories to symlink (default: node_modules)
symlink = ["node_modules"]
# Override directories to copy (Elixir defaults shown)
copy_dirs = ["_build", "deps", "priv/static"]
# Override files to copy
copy = [".env", ".envrc"]
# Directories to skip
skip = ["tmp"]

[setup]
# Override setup command
command = "make setup"
# Override only the detected Node package-manager install command
node_install = "npm install"

[hooks]
# Run after framework dependencies are installed/compiled, before DB setup
post_dependencies = "npm run-script build"
# Run after setup completes
post_setup = "echo done"
```

Encoding and locale are part of the seeded-template compatibility key. If
either setting changes, Werksfeer will not reuse older cached templates. An
existing worktree data directory is never rewritten in place; if its metadata
does not match the current configuration, Werksfeer refuses to use it and
prints the path that must be moved or removed before rebuilding.

## Shared server with a password

Without a private cluster, werksfeer clones, drops and prunes databases on a
shared PostgreSQL server with `psql` and `dropdb`. These commands only know the
process environment. If the server needs a host, user or password, set them
under `[database]`:

```toml
# .worktree.toml
[database]
host = "localhost"
user = "agent"
```

Put the password in the main checkout's `.worktree.local.toml`. Ignore that
file in git so the password stays out of the repository:

```toml
# .worktree.local.toml
[database]
password = "..."
```

Werksfeer passes each key you set as `PGHOST`, `PGPORT`, `PGUSER` or
`PGPASSWORD` to its own database commands, and only to those. A key you set
overrides the environment, because the environment can come from another
project (for example through direnv). A key you leave out keeps the
environment's value. Werksfeer does not write these settings to env files and
does not pass them to `werksfeer exec` or setup hooks, because the application
has its own database configuration. It never prints the password.

`--cleanup` and `--prune` read the same settings from the main checkout, also
when the worktree directory is already gone.

Werksfeer checks the connection once before it clones, cleans up or prunes. If
the server cannot be reached, it warns with the first line of the `psql` error
and skips the database part. The rest of the run goes on.

## Database names and the record

On a shared server each worktree gets two databases, cloned from the project's development and test databases. They are named `worktree_<project>_<branch>_<folder>` and the same with `_test`. `<project>` is the folder name of the main checkout and `<folder>` the folder name of the worktree, each lowercase with other characters turned into `_`. PostgreSQL cuts names at 63 bytes without an error. Werksfeer shortens a name longer than 58 bytes to 47 bytes and ends it with a ten-character hash of the project and worktree paths, for example `worktree_myapp_feature_a_very_long_branch_3f9a1c07de`. The name is the same on every run.

Werksfeer records every database it creates or finds for a worktree in `~/.local/share/werksfeer/databases`, next to the `allocations` and `projects` files. It has one tab-separated line per database: the main checkout path, the worktree path, `dev` or `test`, and the database name. `--cleanup` and `--prune` go by this record, never by how a name ends.

- `--cleanup <path>` drops exactly the databases recorded for that worktree path, whether or not the folder still exists, and removes that worktree's lines from the record. A database that another existing worktree also uses stays. The port/redis allocation is released only in the worktree's own project, and only when that project has no other worktree of the same name.
- `--prune` counts the recorded databases of a worktree that still exists as active. It drops those of worktrees that are gone and removes their records. As before, it drops nothing when a project cannot be inspected or the registry is missing.

Werksfeer takes a lock (the `state.lock` directory next to the record and allocation files) while it changes them or reads a list it is about to act on, so setups that run at the same time cannot overwrite one another's changes. If it cannot get the lock within 30 seconds (`WERKSFEER_LOCK_TIMEOUT`), the command fails and prints an error. A setup also holds a lock of its own per worktree (in `worktree-locks` next to them) from the moment it chooses the database names until it writes the environment files, so when a git hook and a harness both run werksfeer for a new worktree, they take turns. The setup waits up to 900 seconds by default (`WERKSFEER_SETUP_LOCK_TIMEOUT`), long enough to clone a large template, then fails with an error. Werksfeer removes a lock held by a process that is no longer running. `WERKSFEER_MACHINE_ID` overrides the machine identity described in the next section; use it only in tests.

### A server shared between machines

The record, the allocations and the registry are files on one machine. Werksfeer treats the server as remote unless the host is a socket directory, `localhost`, `127.0.0.1` or `::1`. It looks at `PGHOSTADDR` first, then `[database] host`, then `PGHOST`. If `PGSERVICE` is set, or a host value contains a comma (a list of hosts), werksfeer cannot classify the server, so it counts as remote. When the server is remote, other machines may have worktrees there that this machine knows nothing about. When the server is remote, `--prune` drops only databases this machine recorded for worktrees that are gone, and reports how many `worktree_*` databases it left in place because this machine has no record of them. `--cleanup` for a worktree that has no record drops nothing when the folder is gone. While the folder exists, it drops an old-style name only if the worktree's own `.envrc` names that database. Those names always end in a hash of the machine identity (`/etc/machine-id`, or the host name if that file is missing), so two machines that use the same paths never derive the same name. Two machines cannot both claim the same readable name. A database belongs to this worktree only when the record named it before the run, when the pre-0.4.0 rule verified it, or when this run's own `CREATE DATABASE` succeeded. On any server, a database that exists under a name the run reserved but did not create is never reused, whether it was already there or another machine created it while the clone was starting. Werksfeer then tries the machine-specific name once. If that is occupied too, the worktree gets no database: nothing is recorded, nothing is written to its `.envrc`, and werksfeer warns. Records are removed only after the server's list of databases has been read successfully; if that read fails, they stay.

A name that werksfeer exports to a worktree stays in the record whether or not the database exists yet. The project's own tools may create it later under that name (for example `mix test` running `ecto.create`, or Rails `db:prepare`). So when a template database does not exist yet (for example, a new project whose main checkout never created one), werksfeer exports the chosen database name and lets the framework's setup create the database. Under a lock, werksfeer decides once whether a name may be chosen. It may if the record already names it for this worktree, the pre-0.4.0 rule verified that name, this run's own `CREATE DATABASE` created it, or it is absent on the server at that moment. A name that already exists on the server, and that none of those cases cover, is never chosen. Only `--cleanup`, `--prune` of a gone worktree, or an aborted setup whose name was not exported, remove record lines. If the server accepts the connection but cannot list its databases, setup stops with an error and does not change the record or the worktree's environment files. If the server cannot be reached at all, or `psql` is missing, setup skips the database part with a warning. An existing worktree then keeps the database variables already exported for it.

Without direnv, werksfeer passes the managed variables of the `.envrc` (the database names, the port) into the environment of the setup commands, of your `[setup] command`, and of the post-setup hook.

### Worktrees set up before 0.4.0

Before 0.4.0 the names had no project (`worktree_<branch>_<folder>`) and nothing was recorded. A worktree set up that way keeps working without changes. Running `werksfeer` in it again keeps using its databases and adds them to the record, as long as its `.envrc` names those databases, or the worktree has an allocation and no other worktree uses those databases.

`--cleanup` on a worktree without a record drops the two databases with the old names while the folder exists. Once the folder is gone, it drops only databases that end in the worktree name and that no existing worktree of any registered project uses. When it cannot tell whether an existing worktree still uses them, it drops nothing and leaves the databases for `werksfeer --prune`.

Two repositories with a worktree of the same branch and folder name shared one database before 0.4.0: the second `werksfeer` run found the database and silently used it. Werksfeer does not try to repair this. It never drops such a database while either worktree exists. A new worktree no longer shares a database that way, because its database names include the project.

## Pruning orphaned databases

When worktrees are deleted (via `wt remove` or `git worktree remove`), their cloned databases and port/redis allocations remain. Werksfeer can clean them up:

```sh
# Prune current project (drops orphaned DBs, releases stale allocations)
werksfeer --prune

# Prune all registered projects
werksfeer --prune-all
```

Pruning compares `worktree_*` databases against the active worktrees of every registered project, not just the current one. Projects can share a PostgreSQL server, so a database is dropped only when no registered project has an active worktree that owns it. Only stale allocations of the project being pruned are released.

The first time you run `werksfeer` in a project, it records the project in `~/.local/share/werksfeer/projects`. If that file does not exist, `--prune` warns and skips the database part, because it cannot tell which databases belong to other projects. Run `werksfeer` in each project to register it, then prune again. A registered project whose directory no longer exists counts as having no active worktrees.

Private PostgreSQL processes must be stopped before their checkout is removed,
because their control files live in that checkout. Configure
`werksfeer --cleanup` as the harness teardown/archive command. Paseo,
Conductor, and other harnesses with lifecycle hooks can all use the same command.
A harness that archives worktrees without deleting their folders (T3 Code, for
example) can use `werksfeer --cleanup --purge` instead, so an archived worktree
no longer holds a PostgreSQL cluster and build output on disk. Reopening such a
worktree restores the database on the first `werksfeer exec`. Where the harness
runs no teardown at all, `werksfeer --purge-idle` frees the same space on a
schedule; see
[Freeing disk space with `--purge`](#freeing-disk-space-with---purge).
`--prune` remains the recovery path for shared-server clones and stale
port/Redis allocations.

## How the git hook works

The `post-checkout` hook fires on every `git checkout` and worktree creation (via `wt switch -c` or `git worktree add`). Werksfeer only activates when all three conditions are met:

1. It's a branch checkout (not a file checkout)
2. The previous HEAD is the null ref (new worktree, not a branch switch)
3. `.git` is a file (we're in a worktree, not the main checkout or a fresh clone)

If `.worktree.toml` doesn't exist in the repo, the hook exits silently.

## Requirements

- **bash** 3.2+ (ships with macOS, Linux, WSL)
- **git** 2.5+ (worktree support) — [WorkTrunk](https://github.com/max-sixty/worktrunk) (`wt`) recommended for worktree management
- **PostgreSQL client tools** (optional — needed for database cloning)
- **PostgreSQL server tools** (optional — needed for the private provider;
  `pg_config` must resolve the matching `initdb`, `pg_ctl`, and `postgres`)
- **direnv** (recommended — automatically loads each worktree environment and
  starts its configured services in interactive shells)
- **mise or asdf** (optional — honors repository-pinned tools during setup and
  `werksfeer exec`; Mise is preferred when both are installed)
- **curl** (only for installation)

## Development

The CLI and service-provider tests use Bats; shell sources are checked with
ShellCheck:

```sh
test/run
shellcheck -x werksfeer install.sh hooks/post-checkout lib/werksfeer/*.sh lib/werksfeer/services/*.sh
```

## Debug

```sh
WERKSFEER_DEBUG=1 werksfeer
```

## License

MIT
