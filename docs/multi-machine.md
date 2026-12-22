# Multi-machine setup

AI Beacon was built around a single dashboard watching many machines. One server, any number of agent hosts — your laptop, a workstation, a cloud VM, a Raspberry Pi running a long-form refactor — all reporting into the same view.

This page covers naming machines, pointing them at the same dashboard, how the dashboard orders their sessions, and enabling the dashboard to spawn sessions on them.

- [The one-dashboard, many-agents model](#the-one-dashboard-many-agents-model)
- [Naming devices](#naming-devices)
  - [Windows and WSL](#windows-and-wsl)
- [An Oracle per device](#an-oracle-per-device)
- [How cards are ordered](#how-cards-are-ordered)
  - [Pinning a session](#pinning-a-session)
- [Sharing one token across hosts](#sharing-one-token-across-hosts)
- [Spawning sessions from the dashboard](#spawning-sessions-from-the-dashboard)
  - [Environment of dashboard-started sessions](#environment-of-dashboard-started-sessions)
  - [Platform requirements](#platform-requirements)
- [Worktrees](#worktrees)
  - [Cleanup on session exit](#cleanup-on-session-exit)
- [Common patterns](#common-patterns)

## The one-dashboard, many-agents model

There is exactly one `ai-beacon server` (a pod, container, or local process). Every agent host runs the `ai-beacon` CLI with `AI_BEACON_URL` pointing back at that server. The session card UI groups sessions by their reported **device name**, so each machine gets its own row even when several sessions are running on it.

```
   ┌──────────────┐
   │  dashboard   │   ai-beacon server (one)
   │  ai-beacon.… │
   └───────▲──────┘
           │ heartbeats over HTTPS
   ┌───────┴───────────────────┐
   │              │            │
 macbook    workstation     vm-1     ← devices
 (Claude)   (Claude×2)    (Claude)   ← sessions
```

Adding a machine = running `ai-beacon install` there with the dashboard URL and token. There is no server-side registration step; the dashboard discovers each device the first time a session from it reports in.

## Naming devices

Every session reports a device name in its heartbeats, and the dashboard groups by that name. The name is resolved once at session startup, in this order — first non-empty wins:

1. `--device <name>` on `ai-beacon session`.
2. `$AI_BEACON_DEVICE_NAME`.
3. `device_name` in `config.toml` (in the [data directory](configuration.md#data-directory-layout)).
4. The system hostname, with `-wsl` appended inside WSL.
5. Literal `"unknown"`.

You can also **rename a device live** from the dashboard: click the device-group header and type a new name. The change propagates within one heartbeat tick (≤ 5 s) and is persisted to `config.toml` on the affected host, so it survives restarts.

> **Pinned names are immune to dashboard renames.** If a session reported a name that came from `--device` or `$AI_BEACON_DEVICE_NAME`, the dashboard can't rename it — those sources are treated as operator-pinned. To rename a pinned session, restart it with the new flag/env value. Hostname- and `config.toml`-sourced names are renameable.

Duplicate names across hosts are allowed and the dashboard merges them into one group. That's fine if you actually want a `dev` row spanning two boxes; rename one if you don't.

Each device's header also shows its operating system as a text label: **macOS**, **Linux**, **Windows** or **WSL**. A merged group spanning two systems shows both, such as `Windows / WSL`.

### Windows and WSL

A Windows machine and the WSL distribution inside it are two separate devices: sessions in WSL report the OS `WSL`, and when their name would come from the hostname they are named `<hostname>-wsl`, so a Windows host `nuc-001` and its WSL show up as `nuc-001` and `nuc-001-wsl` with no configuration. WSL is recognized from `WSL_DISTRO_NAME` or from a Microsoft kernel release. A name you set with `--device`, `$AI_BEACON_DEVICE_NAME` or `device_name` in `config.toml` is used as given.

## An Oracle per device

An **Oracle** is the long-lived session that owns a device: you ask it for work on that machine and it hands the jobs to its own subagents. Start one from the device's projects root with `--oracle`:

```bash
cd ~/projects
ai-beacon session --oracle -- claude
```

- An Oracle is named `Oracle`, unless you name it on the agent's own command line (`ai-beacon session --oracle -- claude -n FedoraOracle`): then that name shows on its card. Rename it from its card on the dashboard like any other session; it keeps answering to `oracle@<device>`.
- Other sessions reach it as `oracle@<device>`, for example "tell oracle@workstation to review the open PRs" (see [Inter-session messaging](inter-session-messaging.md)). A label with emoji or spaces also works in its short form (`🐧 nuc-001 (WSL)` is `oracle@nuc-001-wsl`), and a session on a device that runs an Oracle reaches it as plain `oracle`. If a device runs two Oracles, the target is ambiguous and your agent asks which one you mean.
- On the dashboard the Oracle comes first in its device group, after any [pinned sessions](#pinning-a-session), and carries an **Oracle** chip. Filters hide it like any other session. A stale Oracle loses its place at the top, unless you turn off [Needs you first](#how-cards-are-ordered), and a device without one shows nothing in its place.

## How cards are ordered

Devices are listed alphabetically. Within a device, [pinned sessions](#pinning-a-session) come first, then the Oracle, then groups of sessions sharing a worktree, then the other sessions by project, branch and start time.

The **Needs you first** toggle, next to the Auto / Cards / List control, decides whether a status change moves unpinned sessions:

- **On** (default): sessions that need your permission move above the other single cards, and stale ones sink to the bottom. They move back once you answer or the session recovers.
- **Off**: a card keeps its place when its status changes, and the Oracle keeps its place even when it is stale. The card highlight, the "N need you" badge, the "Needs you" filter and notifications still point you to the sessions that need you.

The "N need you" badge visits sessions in the order they appear on the board. The choice is saved in the browser, so a phone and a desktop can use different settings.

With the toggle on or off, cards can also shift when a session is pinned or unpinned, when one starts or ends, when its project, branch or device changes, when sessions start or stop sharing a worktree, when a collapsed device opens because a session needs you, or when the Auto view switches a device between cards and list.

### Pinning a session

To keep a session at the top of its device, open the **⋮** menu on its card or list row and choose **Pin to top of device**. **Unpin** in the same menu puts it back. A pinned session shows a pin icon next to its name.

- A pinned session never moves because its status changed, whether **Needs you first** is on or off.
- Several pinned sessions keep the usual order among themselves, with groups that share a worktree first. For a session that shares a worktree the menu says **Pin group to top of device**, because its whole group moves. The group stays on top while any of its sessions is pinned.
- A filter or a collapsed device still hides a pinned session.

Pins have some limits:

- Only connected sessions started with `ai-beacon session` can be pinned. **Monitor only** sessions can't.
- Unpinning needs a connected session too. A pinned session that disconnects keeps its place, and you can unpin it once it reconnects.
- A pin lasts as long as its session. If you exit and start again, even when you resume the conversation, pin it again.
- Everyone who uses the same dashboard sees the same pins and can change them.
- The machine running the session needs an ai-beacon version that supports pinning. With an older one the pin shows, but it is lost when the dashboard restarts.

If the dashboard can't reach the session, it shows an error and the card stays where it is.

## Sharing one token across hosts

The agent token (`AI_BEACON_AUTH_TOKEN`) is the same on every host — the server generates one PSK at first boot and every agent presents that same value. Copy it to each machine via your usual secret-sharing channel (1Password, password manager, `ssh agent-host 'echo … > <data-dir>/token'`, etc.) and run `ai-beacon install` there.

There is no per-user token rotation today — PSK is the only agent auth mode in the standalone server. Rotating means generating a new token on the server and re-running `install` on every agent host.

> If you're deploying with the [Helm chart](deploy.md#any-kubernetes-cluster) on persistent storage and leave `auth.token` unset, the token is auto-generated. Retrieve it with:
>
> ```bash
> kubectl exec -n ai-beacon deploy/ai-beacon -- cat /data/token
> ```

## Spawning sessions from the dashboard

By default the dashboard is a viewer: it surfaces what each agent host reports, and you can attach a terminal to anything running. To go further — **starting** a fresh session on a remote host from the dashboard — that host needs to tell the dashboard which projects live there.

Set `AI_BEACON_PROJECTS_DIR` on the agent host before running `ai-beacon install` (or any `ai-beacon session …`):

```bash
# Single base directory
export AI_BEACON_PROJECTS_DIR=~/projects

# Or multiple, path-list style (':' on Unix, ';' on Windows)
export AI_BEACON_PROJECTS_DIR=~/work:~/oss:~/experiments
```

With that set, the host periodically reports its discovered repositories. The dashboard lists them in that device's **New session** dialog (the **+** button in the device's header, *Start session on {device}*); starting a session in one launches `ai-beacon session -- claude` (or your configured agent) inside the repo. The spawn request goes through the existing agent → server WebSocket — no new ports to open, no SSH involved.

With multiple roots configured, the picker groups projects per root so the device's `~/work` and `~/oss` trees don't collide. The picker's filter field matches both project names and the root's path — typing `oss` scopes the list to projects under `~/oss` without needing to know any project name.

If `AI_BEACON_PROJECTS_DIR` is unset on a host, that host's row stays read-only on the dashboard. You can still watch and attach to terminals, just not spawn.

**Symlinks and case.** Each configured root and the `cwd` the dashboard echoes back are passed through symlink resolution before the agent accepts them, so a symlink that lives lexically inside a root but points outside (e.g. `~/work/escape → /etc`) is rejected. Path comparison matches the host filesystem: case-insensitive on macOS and Windows, case-sensitive on Linux. If you set `AI_BEACON_PROJECTS_DIR=~/Work` on macOS, the dashboard can echo back `~/work` and the spawn still validates; on Linux the cases must match.

### Environment of dashboard-started sessions

A session you start from the dashboard inherits the environment of the ai-beacon session already running on that machine, so API keys (`ANTHROPIC_API_KEY`, `GH_TOKEN`), proxy settings and `PATH` carry over. If you change an exported variable in your shell profile, restart that running session so new ones pick up the change.

A few variables are left out: terminal-specific ones such as `TERM` and `TMUX` (the new terminal sets its own), `AI_BEACON_LOG_FILE` (a log file belongs to one session), and server settings such as `AI_BEACON_AUTH_PASSWORD`, `AI_BEACON_ALLOWED_USERS` and `AI_BEACON_OIDC_*`.

Everything forwarded is visible to the agent. For Jira, [`jira_token_path`](configuration.md#jira-tickets) keeps the token out of the session's environment.

### Platform requirements

**macOS: allow Automation.** If your terminal is Ghostty, Terminal, or a JetBrains IDE (whose new sessions open in Terminal), ai-beacon opens new sessions by scripting that app; with Ghostty, each one opens as a window of the instance you already have running. macOS asks for permission the first time. Allow it: both starting sessions and bringing a session's window to the front depend on it. If you denied it, starting a session fails with an error such as `Not authorized to send Apple events to Ghostty. (-1743)`; turn it back on under **System Settings → Privacy & Security → Automation**.

**Windows: Windows Terminal recommended.** Starting a session opens a new Windows Terminal window when Windows Terminal is installed, and a classic console window otherwise (Windows 10 and older Windows Server releases do not ship Windows Terminal). This holds wherever the running agent is: a classic console, Windows Terminal, or a JetBrains or Alacritty terminal. If the new window cannot open the session's folder, starting the session fails with an error such as `the new terminal could not enter C:\work\repo`. If your Windows user folder name contains `&`, `(`, `)`, `^` or `%`, starting a session fails with `set TMP and TEMP to a folder without …`; point the agent's `TMP` and `TEMP` at a plain folder such as `C:\Temp\ai-beacon`.

**Windows: bringing a session's window to the front.** **Raise terminal window** works for sessions running in a classic console window or in Windows Terminal. In Windows Terminal it brings the right window forward, but not the session's tab. Windows usually refuses to switch windows while you are using another app, the dashboard's browser included. When that happens the session's taskbar button flashes instead; click it to switch to the session. Sessions reached over SSH can't be raised, and neither can sessions in a Windows Terminal version that doesn't link its tabs to their window; for those the button is hidden.

## Worktrees

When a dashboard-spawned session asks to work on an issue or PR, ai-beacon can put it in a fresh git worktree so it doesn't disturb your main checkout. `AI_BEACON_WORKTREE_LOCATION` controls where:

| Value | Layout |
|-------|--------|
| `sibling` (default) | Worktree is created next to the source repo, named `<repo>-<branch>`. |
| `subdirectory` | Worktree is created inside the source repo at `.worktrees/<branch>`. |

`sibling` is the right default for most setups (cleaner top-level project view, easier `cd` between trees). Choose `subdirectory` when your environment doesn't allow writing alongside the project (e.g. a workspace mount that's read-only above the repo root).

Set it per host:

```bash
export AI_BEACON_WORKTREE_LOCATION=sibling
```

…or per session with `--worktree-location`.

### Cleanup on session exit

When a dashboard-spawned session exits, ai-beacon cleans up after itself:

- **Clean worktree → removed.** No modified, staged, or untracked files? The worktree directory is deleted.
- **Dirty worktree → preserved.** Anything uncommitted stays on disk so you can recover the work. The local branch is preserved too.
- **PR merged → local branch deleted.** When the session's GitHub PR is in the `MERGED` state and the worktree was removed cleanly, the corresponding local branch in the main repo is also deleted. The PR's head commit is matched against the local tip first, so any commits you added locally after the merge (e.g. a follow-up tweak that didn't make it into the PR) cause the deletion to be skipped and a warning to be logged. The repo's default branch (`main`, `master`, or whatever `origin`/`upstream` reports) is always protected.
- **PR not merged → local branch preserved.** `OPEN`, `DRAFT`, `CLOSED`, or no-PR-at-all leaves the local branch alone.

PR state is re-fetched at exit, so a PR merged moments before the session ends still triggers the cleanup.

## Common patterns

**A laptop + a beefier workstation, both spawning.**

- Workstation: `AI_BEACON_DEVICE_NAME=workstation`, `AI_BEACON_PROJECTS_DIR=~/projects` — heavy refactors, long test runs, headless agents.
- Laptop: `AI_BEACON_DEVICE_NAME=macbook`, `AI_BEACON_PROJECTS_DIR=~/projects` — interactive work.
- Dashboard: pick whichever device you want to spawn into. Watch both from anywhere.

**A homelab box that only runs scheduled / long-form sessions.**

- Just set `AI_BEACON_DEVICE_NAME=homelab` and run `ai-beacon install`. Skip `AI_BEACON_PROJECTS_DIR` — the box doesn't need to expose project pickers, you'll `ssh` in to start sessions yourself.
- Dashboard shows the row; you attach a terminal when something needs you.

**Mixed OS (macOS + Linux + Windows).**

- Same token, same `AI_BEACON_URL` on each. The binaries are per-platform — see the download step in the in-app setup guide on the dashboard.
- Windows paths in `AI_BEACON_PROJECTS_DIR` work too (`C:\Users\you\projects`); set via PowerShell `$env:AI_BEACON_PROJECTS_DIR`. Use `;` as the separator for multiple roots on Windows: `C:\work;C:\oss`.
- Spawning from the dashboard on Windows opens Windows Terminal when it is installed, else a classic console window; see [Platform requirements](#platform-requirements).
