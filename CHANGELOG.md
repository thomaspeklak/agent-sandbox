# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [0.28.1] - 2026-12-16

### Fixed

- Stop `ags update-image` from reusing nameless intermediate images left by earlier builds as image components. These leftovers inherit the build foundation's labels, so an image without a recorded foundation (for example a new per-project image) could build on one, and after a failed Rust build every retry stacked another toolchain copy on top.
- Let Rust updates in `ags update-image` copy a seeded toolchain when overlayfs rejects renaming it ("Invalid cross-device link").
- Accept the version formats printed by OpenCode v2 when `ags update-agents` installs or updates OpenCode, and show the actual output when the check fails.

### Upgrade notes

- Upgrade the host AGS executable, then run `ags update-image`; the Rust and Glimpse artifacts are rebuilt once. An image already built on a leftover foundation keeps it until `ags update-image --rebase`; `podman image prune` then reclaims the leftover images.

## [0.28.0] - 2026-10-29

### Added

- Declare reusable `[[host_connection]]` Unix-stream and loopback-TCP forwards in trusted host configuration. AGS owns private per-session relays, bounded clients, startup checks, and cleanup without sharing host supplementary groups or binding services to the LAN.
- Allow prepare hooks to request explicitly granted connection names with `connections`; repository overlays cannot define endpoints. Lockdown omits configured connections and rejects hook requests. See [host connections](docs/HOST_CONNECTIONS.md) for SSH, API-broker, and MCP recipes.
- Report enabled host endpoint reachability in `ags doctor` (transport checks only, not protocol authentication).

### Security

- Deliver literal hook environment values through the private runtime env file rather than exposing them in Podman command-line arguments. Explicit CLI environment overrides retain precedence.

### Fixed

- Keep host Unix socket setup compatible with macOS while preserving nonblocking connections and close-on-exec descriptors.
- Map the invoking rootless user's identity to the image's `dev` UID/GID (1000) so private host relay sockets remain accessible inside the sandbox.
- Select pasta when slirp4netns is unavailable and pasta is installed, preserving the configured host-loopback policy.

### Upgrade notes

- Upgrade the host AGS executable and start a new session. No standard image rebuild is needed; custom images using TCP forwards require `/usr/bin/python3`. Host connections require local Podman and are omitted in lockdown.

## [0.27.0] - 2026-10-13

Prepare your sandbox before it starts: trusted startup hooks can connect a launch to your own host-side tooling without custom AGS builds or container images.

### Added

- Declare optional `[[prepare_hook]]` executables in global or project configuration. Hooks receive a versioned JSON launch context and contribute environment values, generated read-only files, host bind mounts, and 1Password references before container creation.
- Compose global and project hooks with deterministic precedence: later declarations win within each scope, project hooks override global hooks, and explicit known-key CLI options take priority. Hooks run in bounded parallel batches with timeouts, output limits, and peer cancellation on failure.
- Explore the protocol with `ags hooks describe` and `ags hooks schema`, validate responses without execution using `ags hooks validate`, or run one approved hook with `ags hooks test`. Test output is redacted; **testing executes host code and is not a dry run**. Shell completions include the new commands.
- Resolve surviving hook `op://` references together in one deduplicated `op inject` batch. Known-key overrides discard unused references before lookup; existing `--op-secret-set` Secure Note injection keeps its final overwrite behavior but cannot prune hook lookups in advance.
- Publish a [startup hooks guide](https://github.com/thomaspeklak/agent-sandbox/blob/v0.27.0/docs/STARTUP_HOOKS.md), input/output JSON schemas, troubleshooting advice, and an optional standalone Pi intercom namespace example. The example hook is installed and enabled separately.

### Security

- Require explicit host-execution approval tied to the hook declaration, arguments, entrypoint contents, and project scope. Changed hooks require fresh approval; AGS executes a private copy of the approved entrypoint and refuses untrusted project hook overlays. **Approval is not a sandbox or transitive integrity check**: imported code, libraries, and scripts passed as interpreter arguments are not content-tracked.
- Reject malformed responses, reserved environment keys, protected runtime/trust/cache mounts, and ambiguous destination overlaps. Lockdown rejects surviving hook secret references and host bind contributions, but **approved hooks still run with host-user authority**, including in lockdown.

### Upgrade notes

- Upgrade the host AGS executable; no image rebuild is needed. Hooks are opt-in, so existing configurations continue unchanged. Hook secret references require a host 1Password CLI supporting `op inject`.

## [0.26.0] - 2026-10-07

### Added

- Reclaim pnpm workspace caches left behind by deleted or replaced checkouts with `ags prune-workspace-caches`. Preview cleanup with `--dry-run`, adjust the observed-orphan grace period, and leave valid checkouts and unrelated caches untouched.
- Clean up safely in the background: running **and stopped** container mounts and pending launches protect their caches, and failed container inspection prevents deletion. Low CPU/I/O priority and bounded, resumable deletion keep maintenance work limited, even for large caches.
- Schedule daily cleanup with the optional systemd user service and timer, including catch-up after missed runs, or use the documented cron alternative. The systemd service uses a **one-day grace period** from first orphan detection; the standalone command retains its seven-day default. Upgrade the host AGS executable before enabling maintenance and install the scheduler explicitly—`ags install` does not enable it automatically.

### Removed

- Retire this repository's unused Beads issue tracker and agent workflow integration. The sandbox's bundled `br`/`bv` tools remain available for other projects.

## [0.25.0] - 2026-10-06

### Added

- Pin the image-owned pnpm with `[sandbox].pnpm_version`, also available in the config editor. Omitted or `"latest"` follows the latest stable release; exact versions retain SHA-512 integrity verification and fail without fallback when unavailable.
- Use `ags update-image --rebase` to refresh the Fedora base within its current release and restart accumulated OS update layers.

### Changed

- Update sandbox images incrementally by reusing independently cached OS checkpoints, Rust, pnpm, vendor tools, and Glimpse. Unchanged components are not rebuilt, and no-op updates retain the existing image. The first update after upgrading builds the new component baseline once; upgrade AGS, then run `ags update-image`.
- Create missing images through the same verified pipeline as explicit updates. Candidates are checked offline without host credentials or workspaces before publication, with per-image locking and interrupted-publication recovery. Existing images are never updated during normal launches.
- Build from recipes embedded in AGS. `[sandbox].containerfile` now receives reference copies; editing those copies no longer customizes image builds.

### Fixed

- Ensure first-time image creation installs Rust's rustfmt and Clippy components and exposes the compiler while building Glimpse with an isolated Cargo cache.

## [0.24.1] - 2026-10-01

### Fixed

- Keep host popup and renderer diagnostics, including native library warnings, in private host-only logs instead of agent terminals. Retain those logs after session cleanup and report their location on startup failures.
- Let Pi clipboard paste wait for host approval instead of timing out after three seconds. Repeated paste keys insert only once, and canceled or stale requests do not modify the editor. Start a fresh AGS session after upgrading; no image rebuild is needed.

## [0.24.0] - 2026-09-30

### Added

- Configure browser startup waiting with `[browser].startup_timeout_ms`; the default remains 5000 milliseconds.

### Changed

- `ags update-agents` installs and verifies immutable runtime generations without changing existing sandboxes. New sandboxes use the selected generation; failed updates leave that selection intact.
- Automatically clean obsolete runtime generations and legacy installations while retaining the current, previous, and all generations protected by running or stopped containers or pending launches. Abandoned incomplete candidates are collected only after safety checks.
- Give normal sandboxes persistent per-worktree pnpm development caches, separate from the updater download cache; lockdown sessions use temporary storage. Rebuild with `ags update-image` for pnpm 11.27.1 and reinstall dependencies in idle worktrees if pnpm reports `ERR_PNPM_UNEXPECTED_STORE`.
- Upgrade the host AGS executable before running `ags update-agents`; old launchers cannot coordinate with generation cleanup.

### Fixed

- Keep current and previous generations unchanged when a verified update has identical runtime contents. Changed generations share unchanged immutable files to reduce disk usage.

### Security

- Mount published agent runtimes read-only, verify candidates without network or updater-cache access, and reject writable mounts that would expose protected runtime and cache directories.

## [0.23.0] - 2026-09-21

### Added

- Configure the Chromium window class with `[browser].window_class` for integration with desktop window-management rules.

### Changed

- Isolate browser mode by launching a dedicated browser with an ephemeral profile and dynamically allocated host debugging port for each AGS session. The sandbox DevTools endpoint remains `http://127.0.0.1:9222`.
- Browser cookies and login state no longer persist between normal sessions, and concurrent sessions no longer share or terminate each other’s browser.

## [0.22.0] - 2026-09-15

### Added

- Install and list sandbox-compatible Node.js versions with `ags node install` and `ags node list`. Installed versions persist across sessions and are mounted read-only inside ordinary sandboxes.
- Automatically select installed Node.js versions from the nearest workspace `.nvmrc`, including major-version selectors and `v`-prefixed versions. Missing versions show installation instructions instead of triggering downloads; agent launchers retain their baseline runtime.

### Changed

- Include mise from upstream’s `jdxcode/mise` COPR repository in the sandbox image. Run `ags update-image` after upgrading to enable project-specific Node.js versions. Lockdown sessions continue using the image baseline without managed runtime mounts.

## [0.21.1] - 2026-09-11

### Fixed

- Eliminate npm “Unknown env config” warnings when starting agents in the sandbox. Restart AGS after updating; no image rebuild is needed for this fix.
- Restore pnpm’s release-age, install-script, and storage settings using its supported configuration format, and align global binary paths between sandbox sessions and agent updates.

## [0.21.0] - 2026-09-10

### Added

- Select which agent CLIs to install through `ags tools`. Disabled agents are excluded from sandbox mounts, while their host authentication and settings are preserved.
- Select GitHub-release tools through the tool catalog, with verified, architecture-specific download locks.

### Changed

- Install OpenCode from checksum-verified standalone releases instead of pnpm, with recovery from interrupted updates. Run `ags update-agents` to migrate.
- `ags tools` now edits only the selected base configuration, without applying repository-local overlays.

### Fixed

- Stop persisting interactive terminal output and TUI redraws through Podman, preventing excessive journal and syslog growth and unnecessary retention of session content. Restart existing AGS sessions after updating; no image rebuild is needed for this fix.
- Route `xdg-open` and `sensible-browser` through the auth proxy so third-party tools can open URLs using the host approval flow.
- Ensure the sandbox user's local data directory exists with correct ownership.

## [v0.20.1] — 2026-08-25

### Bug Fixes

- Fix pnpm global OpenCode path resolution (#17) (9e8e748)

## [v0.20.0] — 2026-08-24

### Features

- first draft of tools package manager (#7) (7139a9f)

## [v0.19.0] — 2026-08-20

### Features

- feat: inject sandbox context into OpenCode (33d2c71)

## [v0.18.1] — 2026-08-16

### Bug Fixes

- fix: retry transient op execution failures (ded0330)
- fix: install Codex from standalone releases (2efe42c)

## [v0.18.0] — 2026-08-12

### Features

- feat: add per-run container environment flags (67c5815)

## [v0.17.1] — 2026-07-30

### Bug Fixes

- fix: compile 1Password payload support on macOS (f5a3ccb)

## [v0.17.0] — 2026-07-30

### Features

- feat: inject 1Password Secure Note environment sets (#15) (45e4c35)

### Chores / Other

- plan 1Password secret set injection (8f778f1)

## [v0.16.0] — 2026-07-29

### Chores / Other

- build(container): refresh Fedora 44 toolchain (e698300)
- build(container): upgrade Fedora to 44 (96314b3)

## [v0.15.0] — 2026-07-29

### Features

- Add host command secret source (#12) (5134000)
- feat: add searchable documentation site (dbdc964)
- Build agent sandbox Pages showcase (4541a72)

## [v0.14.2] — 2026-07-28

### Bug Fixes

- Make sandbox image updates failsafe (#11) (e1e2857)

## [v0.14.1] — 2026-07-08

### Bug Fixes

- Fix Podman pasta networking compatibility (#10) (dd7b139)

## [v0.14.0] — 2026-06-23

### Features

- feat: add clipboard approval dialogs (58bd652)

### Chores / Other

- Remove bv from sandbox image (1ed1bc9)

## [v0.13.0] — 2026-05-16

### Features

- feat: add clipboard bridge (78ad203)

### Bug Fixes

- fix: route pi image paste through clipboard shim (802d1ea)

## [v0.12.0] — 2026-05-11

### Features

- feat: clean old image after update-image (4aef1db)

### Bug Fixes

- fix sandbox agent pnpm resolution (b016056)

### Chores / Other

- Reduce sandbox image build artifacts (0da56c6)

## [v0.11.4] — 2026-05-11

### Chores / Other

- chore(security): update vulnerable Rust deps (dbbea57)

## [v0.11.3] — 2026-05-11

### Chores / Other

- Update Pi package scope (d17c49e)

## [v0.11.2] — 2026-05-01

### Bug Fixes

- Fix clippy release blockers (825f0d7)
- Harden lockdown sandbox defaults (943e2b0)
- Fix update-agents stale Pi fallback (71528c8)
- fix(container): handle nested bv release archive (#6) (775b230)

## [v0.11.1] — 2026-04-22

### Bug Fixes

- fix(ci): fall back when sccache is unavailable (9cc182a)

## [v0.11.0] — 2026-04-22

### Features

- Keep host UI sidecar alive for full AGS session (2ef7936)
- Add PSP safety rails and warnings (6d0bbd1)
- Gate repo-local AGS overlays behind trust (84c3bbf)
- Add AUR packaging and publish workflow (6040c3c)

### Bug Fixes

- Harden auth proxy URL matching and prompts (481fd19)
- Harden AGS runtime dirs and sockets (693e6e7)
- fix(aur): generate PKGBUILD from release version (5dce2e9)
- fix: update AUR packaging for agent-sandbox release (1d63d2b)
- fix: update AUR packaging for agent-sandbox release, add info how to smoke test a clean install in an Arch container (301739c)
- fix: update AUR packaging for agent-sandbox release (0e522e3)

### Chores / Other

- chore: block git worktree prune in sandbox via dcg (5addc3f)
- build(container): add sccache support in sandbox image (bf6c57d)
- build(rust): enable sccache wrapper repo-wide via Cargo config (c2c86b5)
- Merge branch 'main' of github.com:thomaspeklak/agent-sandbox (8d150d7)
- Merge pull request #4 from thomaspeklak/feature/release-to-archlinux-user-repository (7cb482b)
- Merge branch 'main' into feature/release-to-archlinux-user-repository (2666285)

## [v0.10.0] — 2026-03-29

### Features

- Add lockdown mode for hardened agent sessions (a509b96)

### Chores / Other

- docs: document lockdown mode (d8b8d43)

## [v0.9.0] — 2026-03-28

### Features

- Add harness defaults flag for runs (97e0cdf)
- feat(glimpse): route sandbox ui through host-ui shim (5c42f05)

### Bug Fixes

- fix(selinux): stop relabeling sandbox bind mounts (bd6efd8)

### Chores / Other

- docs(glimpse): add user-facing setup and troubleshooting guide (80582f7)
- docs(policy): enforce 500-line source file limit (819455b)
- refactor(core): split large cli config and plan files (c705b7b)
- refactor(runtime): split auth proxy and webview relay files (552cbf2)
- refactor(config-editor): split ui into focused files (5036818)

## [v0.8.0] — 2026-03-26

### Features

- feat(cli): add --root run flag for root-capable agent sessions (fe02d15)
- feat(config-editor): add TUI config editor (`ags config`) (fffa18d)
- feat(ags): add --stop-when-done flag for tmux mode (49b92fb)
- feat(auth-proxy): use host UI for proxied localhost URLs (fab1e12)
- feat(auth-proxy): add localhost proxy choice for browser opens (f64aaf8)
- feat(ags): add host UI and webview relay plumbing (1a6b635)

### Bug Fixes

- fix(root): add --user=root to podman args so root mode actually works (6c73314)
- fix(agent): remove apt from root mode prompt hint (Fedora-based image) (71b5390)
- fix(cli): merge duplicate run-flags sections in help output (4261ba6)
- fix(agent): symlink claude binary to prevent native-install startup warning (5f6b0bc)
- fix(auth-proxy): handle proxy dialog selection (529cd83)

### Chores / Other

- style: fix clippy warnings in config editor (38239ae)
- style: apply cargo fmt formatting (74653b0)
- refactor(ags): simplify and deduplicate across crate (-720 lines) (f22da62)

## [v0.7.0] — 2026-03-15

### Features

- feat(ags): support repo-local config overlays (c386ba9)
- feat: add guard yolo mode and dcg visibility (e96cb77)
- feat: integrate dcg into sandbox guards (10f1c7b)

### Bug Fixes

- fix: use EXIT trap for dcg temp file cleanup in guard hook (66b05f9)

### Chores / Other

- style: run cargo fmt (5151603)
- chore(beads): close agent-sandbox-l39 (49aa0f8)
- chore(git): stop tracking beads history exports (3597233)
- refactor: remove pi bash path heuristics (a6926f4)

## [v0.6.0] — 2026-03-13

### Features

- feat(psp): integrate podman-socket-proxy mode (bc2df72)

### Bug Fixes

- fix(pi): allow extensions by default (382ea01)

### Chores / Other

- chore: fix formatting and clippy issues (b1b3f7c)

## [v0.5.1] — 2026-03-12

### Bug Fixes

- fix(run): add runtime --add-dir flag (2f4f8f4)

## [v0.5.0] — 2026-03-12

### Features

- feat(install): add -m dir mount flag (05b2364)

### Bug Fixes

- fix(auth-proxy): support sockaddr_in on macos (99990cc)

### Chores / Other

- chore(beads): update issue state (366febb)
- chore(git): ignore beads history exports (11a8a06)

## [v0.4.0] — 2026-03-12

### Features

- feat: add update-available notification via GitHub releases (4b2609a)
- feat: add ephemeral auth proxy for sandbox browser opens and OAuth callbacks (616a02f)
- feat(guard): add Claude Code PreToolUse guard hook and plugin (5afd84d)

### Bug Fixes

- fix: resolve fmt clippy and test issues (32393e9)
- fix: set HOME/PATH explicitly for Claude install fallback (#3) (30d535d)

### Chores / Other

- chore: add beads issue tracker (00e3844)
- merge: integrate feat/claude-guard-hooks into main (6d7b545)
- merge: resolve conflicts with main (auth proxy + guard hooks) (8cf2b4f)
- Dim sandbox-on indicator and add JDK (aa1d26f)

## [v0.3.0] — 2026-03-10

### Features

- feat: add tmux sandbox support (0891d30)
- feat(run): inject concise host-service hint into agent prompts (0d6a420)
- feat(sandbox): add psql client and Postgres quick-connect docs (aece58c)
- feat(run): inject host-service runtime hints in sandbox (0d73e41)
- feat(update): bundle br/bv releases into sandbox image (4b6f1f0)
- feat(guard): move sandbox indicator out of footer (ab34af6)

### Chores / Other

- docs: clarify host service access from sandbox (db0f9d1)

## [v0.2.0] — 2026-03-06

### Features

- feat(guard): surface sandbox mode and add AGS_SANDBOX marker (35fecae)
- feat(install): add --add-agent-mounts bootstrap option (338f8c3)
- add shell completion generation for bash zsh and fish (d6d2ebf)

### Bug Fixes

- ags: stop forcing PI_CODING_AGENT_DIR for pi (48f2be6)

### Chores / Other

- refactor(config): replace implicit agent sandboxes with explicit agent_mounts (c81bd0e)
- chore(security): disable npm/pnpm lifecycle scripts in sandbox (2f63cd8)
- docs: describe explicit agent_mount-based state and setup (2b98eab)

## [v0.1.2] — 2026-03-05

### Bug Fixes

- Fixed a Claude regression where the generated `/usr/local/pnpm/claude` wrapper forced `HOME=/opt/claude-home`, causing Claude to ignore mounted `/home/dev/.claude` state and show first-run onboarding.
- Updated the generated Claude wrapper to preserve runtime `HOME` and only prepend `/opt/claude-home/.local/bin` to `PATH`.
- Added regression tests for `ags update-agents` script generation to ensure update/install still use persistent Claude install paths while runtime `HOME` remains untouched.

## [v0.1.1] — 2026-03-05

### Bug Fixes

- Made `ags update-agents` robust for Claude updates by forcing persistent Claude home/path (`/opt/claude-home`) during update/install.
- Added fallback reinstall via `install.sh` when `claude update` fails.
- Replaced Claude shim in `/usr/local/pnpm/claude` with a wrapper that always exports persistent `HOME` and `PATH`, so `claude` in `--agent shell` uses the updated persistent installation.

## [v0.1.0] — 2026-03-05

### Features

- Rust rewrite of the sandbox launcher CLI (`ags`) with rootless Podman execution.
- Multi-agent runtime support: `pi`, `claude`, `codex`, `gemini`, `opencode`, and `shell`.
- Config-driven mounts, tool wiring, secret resolution, SSH bootstrap, and browser sidecar support.
- New release automation via GitHub Actions on `v*` tags.

### Bug Fixes

- Added external git metadata mount handling for linked worktrees/submodules.
- Improved install/update flows and sandbox bootstrap behavior.

### Chores / Other

- Project rename from `pi-sandbox` to `agent-sandbox`.
- Expanded user and contributor documentation (`README`, `docs/*`, `CONTRIBUTING.md`).
- Added reusable release prompt under `.pi/prompts/release.md`.
