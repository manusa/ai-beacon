# Configuration

Every knob `ai-beacon` exposes. The [main README](../README.md) and the in-app setup guide (rocket icon, top bar) cover the variables you need to start. Reach here when you outgrow the defaults.

- [Agent (client) configuration](#agent-client-configuration)
- [Server configuration](#server-configuration)
- [Helm values](#helm-values)
- [Config file (`config.toml`)](#config-file-configtoml)
- [Data directory layout](#data-directory-layout)

## Agent (client) configuration

These apply to the machine running the wrapped coding agent (`ai-beacon session -- claude`, or the auto-installed hooks).

| Variable | Purpose | Default |
|----------|---------|---------|
| `AI_BEACON_URL` | Dashboard server URL. | `http://localhost:8080` |
| `AI_BEACON_AUTH_TOKEN` | Bearer token for agent → dashboard heartbeats. The dashboard generates this on first boot; copy it from the setup guide. | _(required)_ |
| `AI_BEACON_DEVICE_NAME` | Friendly device name shown on session cards and the device-grouped grid. | hostname (`<hostname>-wsl` inside WSL, see [Windows and WSL](multi-machine.md#windows-and-wsl)) |
| `AI_BEACON_PROJECTS_DIR` | Base directories of your repositories. Enables the dashboard's **New session** dialog and its worktree workflows. Accepts a single path or a list joined by the OS path separator (`:` on Unix, `;` on Windows) for multiple roots — e.g. `~/work:~/oss`. Disabled when unset. | _(unset)_ |
| `AI_BEACON_WORKTREE_LOCATION` | Where new worktrees are created relative to the source repo. `sibling` (default) places them next to the repo; `subdirectory` places them inside it. | `sibling` |
| `AI_BEACON_LOG_FILE` | Write a log file there. Absolute path, or a bare filename rooted under `<data-dir>/logs/`. | _(unset: no log file)_ |
| `AI_BEACON_LOCAL_MARGINS` | Windows only. Right margins that keep the agent's lines wrapping correctly while a smaller browser watches; `0`, `false`, `off` or `no` turns them off. See [A smaller browser is watching](connect-agent.md#a-smaller-browser-is-watching). | `on` |
| `AI_BEACON_REPLAY_LOG` | Turns off the session output log a wrapper can keep for browser replays: any value other than `1`, `true`, `on` or `yes` turns it off. The standalone wrapper keeps no log yet, so it has no effect there. | _(unset)_ |
| `AI_BEACON_DATA_DIR` | Directory for `config.toml`, the auth token, logs, and session data. Used by every `ai-beacon` command. Must be an absolute path. See [Data directory layout](#data-directory-layout). | _(platform config dir)_ |
| `AI_BEACON_JIRA_URL` | Jira instance base URL (e.g. `https://acme.atlassian.net`, or `https://jira.example.com/jira` for a Data Center install under a subfolder). Enables pasting a Jira ticket into the *Implement issue* mode. Disabled when unset. Falls back to a generic `JIRA_URL` if unset — but it is **never** inferred from the ticket URL you paste. | _(unset)_ |
| `AI_BEACON_JIRA_EMAIL` | Your Atlassian account email. Set it for **Atlassian Cloud** (the API token is used as a Basic-auth password); leave it unset for **Data Center**, where the token is sent as a Bearer PAT. Falls back to a generic `JIRA_USER` if unset. | _(unset)_ |
| `AI_BEACON_JIRA_TOKEN` | Jira API token. Prefer `jira_token_path` in the config file so the secret stays in a file rather than your shell environment. Falls back to a generic `JIRA_TOKEN` if unset. | _(unset)_ |

Set these in your shell profile (`~/.zshrc`, `~/.bashrc`, etc.) so every session inherits them:

```bash
export AI_BEACON_URL=https://ai-beacon.example.com
export AI_BEACON_AUTH_TOKEN=…
export AI_BEACON_DEVICE_NAME=macbook
export AI_BEACON_PROJECTS_DIR=~/work:~/oss
```

`ai-beacon install` persists `AI_BEACON_URL` and `AI_BEACON_AUTH_TOKEN` into the config file, so hooks keep working even if the env vars aren't exported from the shell that launches the agent. See [Connecting an agent](connect-agent.md).

**Set by the wrapper.** You normally don't set this one yourself:

| Variable | Purpose |
|----------|---------|
| `AI_BEACON_AUTH_TOKEN_FILE` | Path to a file holding the agent token. `ai-beacon session mcp`, the server behind the [messaging tools](inter-session-messaging.md), reads it in preference to `AI_BEACON_AUTH_TOKEN`. The wrapper sets it on the `ai-beacon` MCP entry it gives opencode, pointing at the session's token file (see [Data directory layout](#data-directory-layout)), so the token itself stays out of opencode's environment. If the file is missing, the tool server refuses to start, and a running one stops: the file is deleted when its session ends. See [Your opencode configuration](connect-agent.md#your-opencode-configuration). |

**Set by the opencode plugin.** You don't set this one yourself:

| Variable | Purpose |
|----------|---------|
| `AI_BEACON_WATCH_KEEP_ALIVE` | Set to `1` by ai-beacon's opencode plugin in the environment of the background `ai-beacon hook watch` it starts, never in opencode's own: that process then reports, every 20 seconds while opencode runs, the session opencode reported a state for last (usually the one its window shows). Not set in opencode 2's shared background service; there each opencode window's own `ai-beacon hook watch`, which ai-beacon's window plugin starts, gets it instead and reports the session that window showed last. See [opencode sessions starting and ending](connect-agent.md#opencode-sessions-starting-and-ending). |

Sessions you start from the dashboard inherit the environment of the ai-beacon session already running on that machine. See [Multi-machine setup § Environment of dashboard-started sessions](multi-machine.md#environment-of-dashboard-started-sessions).

**Symlinks and case.** The agent resolves symlinks before validating each `cwd` it accepts from the dashboard, so a symlink that points outside a configured root is rejected even if it lives lexically inside one. Path comparison matches the host filesystem: case-insensitive on macOS and Windows, case-sensitive on Linux — a dashboard-echoed `cwd` that differs only in case from the configured root validates on macOS/Windows and is rejected on Linux.

### Jira tickets

With `AI_BEACON_JIRA_URL` and `AI_BEACON_JIRA_TOKEN` set (plus `AI_BEACON_JIRA_EMAIL` on Atlassian Cloud — leave it unset on Data Center), pasting a ticket URL (`https://acme.atlassian.net/browse/ABC-123`) into the *Implement issue* mode starts a session seeded with the whole ticket: description, comments, links, subtasks and metadata. Jira is an issue **tracker**, not a git host — the branch and the pull/merge request still go to the project's own GitHub or GitLab remote, so the project needs an authenticated `gh` or `glab` just as it does for a GitHub/GitLab issue.

A few things worth knowing:

- **Mint a fresh API token.** Atlassian has been force-expiring older unscoped tokens; an expired one fails with no useful message. Create one at *Account settings → Security → API tokens*.
- **The ticket is read once, at spawn.** Nothing in the agent session re-reads Jira, and there is no Jira CLI there, so the snapshot is all it has. If it needs something the ticket does not contain, it is told to ask you rather than go looking.
- **`jira_token_path` keeps the token out of the agent's reach; the env var does not.** The token never goes on the session's command line either way. But a session inherits its parent's environment and re-runs your login profile, so a `AI_BEACON_JIRA_TOKEN` you exported is readable from inside the session; a token in a file the wrapper reads is not.
- **Already export `JIRA_*` for another tool?** If the `AI_BEACON_JIRA_*` vars and the config file are all unset, ai-beacon falls back to the generic `JIRA_URL`, `JIRA_USER` (read as your account email), and `JIRA_TOKEN` many Jira tools use. The `AI_BEACON_`-prefixed vars and the config file always take precedence. The base URL is still required from one of these sources — it is **never** inferred from the ticket URL you paste, so the token only ever reaches the instance you configured.
- **Paste the URL; you can't search Jira here.** The typeahead searches GitHub and GitLab only, and the field says so if you type a bare ticket key.
- **If the read fails, the session still starts.** A network blip, an expired token or a deleted ticket doesn't block the spawn — you get a *"Couldn't read ABC-123 from Jira"* notice, and the agent opens by asking you for the ticket rather than guessing at it.
- **Reviews read the tickets a PR names.** The *Review PR* mode preloads the Jira tickets named in the PR's title, description or branch name through the same settings; see [GitHub integration](github.md#workflow-prompts). Without these settings the review still starts, and the agent is told which tickets to read with whatever Jira access it has.

If the dialog says the agent has no Jira credentials, the agent process is not seeing your settings. Either export the variables in the shell profile that launches your agent and restart the session, **or** add `jira_url` and `jira_token_path` (plus `jira_email` on Atlassian Cloud) to the config file below — the config file is re-read each time the dialog asks, so that route needs no restart.

### Session-command flags

`ai-beacon session -- <agent-cmd>` accepts these (most have an env-var fallback above):

| Flag | Purpose |
|------|---------|
| `--dashboard-url <url>` | Override `$AI_BEACON_URL` for this run. |
| `--device <name>` | Override `$AI_BEACON_DEVICE_NAME`. |
| `--oracle` | Run the session as the device's Oracle: it is named `Oracle`, other sessions reach it as `oracle@<device>`, and the dashboard puts it first in its device group, after any pinned sessions. See [An Oracle per device](multi-machine.md#an-oracle-per-device). |
| `--project <dir>` | Project directory shown on the session card. Defaults to the current working directory. |
| `--projects-dir <dirs>` | Override `$AI_BEACON_PROJECTS_DIR`. Accepts a single path or a list joined by `:` (Unix) / `;` (Windows) for multiple roots. |
| `--worktree-location sibling\|subdirectory` | Override `$AI_BEACON_WORKTREE_LOCATION`. |
| `--session-id <uuid>` | Pre-assign a session ID. By default a UUID is generated. |
| `--log-file <path>` | Override `$AI_BEACON_LOG_FILE`. |
| `--capture-bytes <dir>` | Capture raw byte streams under `<dir>`: `agent-pty.bin` (pre-compositor PTY chunks), `local-stdout.bin` (post-compositor terminal output), `events.jsonl` (timing/resize), and `manifest.json`. Useful when reporting terminal rendering issues (especially Windows ConPTY); share the directory with maintainers so the session can be replayed offline. Each session overwrites `<dir>`, so this flag fits a single targeted capture; for recurring capture use `--capture-bytes-auto-routed`. |
| `--capture-bytes-auto-routed` | Capture each session into its own subdirectory at `<data-dir>/sessions/agent-session-<id>.capture/`, keeping the 45 most recent runs (older runs are pruned automatically). Use when you want to leave capture on across several sessions (add the flag to your launcher script, reproduce a few sessions, then remove it). Wins over `--capture-bytes` if both are set. |

Flags marked `(internal)` in `--help` are populated by the dashboard when it spawns a session and aren't intended for direct invocation.

## Server configuration

These apply to the machine running `ai-beacon server` (or the container / pod).

| Variable | Purpose | Default |
|----------|---------|---------|
| `AI_BEACON_AUTH_TOKEN` | Agent bearer token the server validates. When unset, the server generates a 64-hex-char token and writes it to `<data-dir>/token`. | _(auto-generated)_ |
| `AI_BEACON_AUTH_PASSWORD` | Browser login password (default auth mode). When unset, generated and written to `<data-dir>/password`. | _(auto-generated)_ |
| `AI_BEACON_DATA_DIR` | Directory for `config.toml`, the auth token, password, logs, and session data. Must be an absolute path. See [Data directory layout](#data-directory-layout). | _(platform config dir)_ |
| `AI_BEACON_ALLOWED_USERS` | Comma-separated allowlist of usernames permitted to sign in. Required by OIDC and proxy-header modes. | _(unset)_ |
| `AI_BEACON_ALLOWED_ORIGINS` | Comma-separated extra browser origins allowed to open the dashboard's live connections. See [Behind a reverse proxy](#behind-a-reverse-proxy). | _(unset, same-origin only)_ |
| `AI_BEACON_OIDC_ISSUER` | OIDC issuer URL (e.g. `https://accounts.google.com`). | _(unset)_ |
| `AI_BEACON_OIDC_CLIENT_ID` | OIDC client ID. | _(unset)_ |
| `AI_BEACON_OIDC_CLIENT_SECRET` | OIDC client secret. Use `--oidc-client-secret-file` instead when running on shared hosts to keep the secret out of `argv`. | _(unset)_ |
| `AI_BEACON_OIDC_SCOPES` | Comma- or space-separated OIDC scopes. `openid` is always included. | `openid,profile,email` |
| `AI_BEACON_OIDC_REDIRECT_URL` | OIDC callback URL registered with your IdP. | _(unset)_ |
| `AI_BEACON_OIDC_DISPLAY_NAME` | Label rendered on the "Sign in with X" button. | Derived from issuer host |

> OIDC env vars also accept the Hugging Face Spaces aliases (`OPENID_PROVIDER_URL`, `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET`, `OAUTH_SCOPES`) as a fallback. See [Authentication](auth.md).

### `ai-beacon server` flags

| Flag | Purpose | Default |
|------|---------|---------|
| `-a, --address <addr>` | Listen address (e.g. `:8080`, `127.0.0.1:9000`). | `:8080` |
| `--auth <mode>` | `""` (password, default), `none`, `proxy-header`, or `oidc`. | `""` |
| `--auth-token <token>` | Agent bearer token (overrides `$AI_BEACON_AUTH_TOKEN`). | _(env / generated)_ |
| `--password-file <path>` | Read the browser password from the file's first line; wins over `AI_BEACON_AUTH_PASSWORD` and the data-dir password. An empty first line stops the server with an error. | _(unset)_ |
| `--data-dir <path>` | Override `$AI_BEACON_DATA_DIR`. | _(env / platform config dir)_ |
| `--trusted-proxies <cidrs>` | CIDRs whose immediate-peer requests are trusted to relay `X-Forwarded-*`. Required by `--auth=proxy-header`; also makes login rate limiting and the request log use the client IP from `X-Forwarded-For`. List only the proxies' own addresses; see [Client IP behind a proxy](#client-ip-behind-a-proxy). | _(empty, trust none)_ |
| `--allowed-users <names>` | Sign-in allowlist (overrides `$AI_BEACON_ALLOWED_USERS`). Required by `--auth=proxy-header` and `--auth=oidc`. | _(env / unset)_ |
| `--allowed-origins <urls>` | Extra browser origins (`scheme://host[:port]`, comma-separated or repeated) allowed to open the dashboard's live connections and, from browsers that send no fetch metadata, to sign in and out (overrides `$AI_BEACON_ALLOWED_ORIGINS`). With `--auth=none` or `--auth=proxy-header`, also the names (besides IP addresses and `localhost`) the dashboard answers to; see [None](auth.md#none-no-browser-auth) and [Proxy-header](auth.md#proxy-header-identity-aware-reverse-proxy). An invalid entry stops the server with an error. See [Behind a reverse proxy](#behind-a-reverse-proxy). | _(env / unset)_ |
| `--host-check` | With `--auth=none` or `--auth=proxy-header`, answer only to an IP address, `localhost` or an `--allowed-origins` name (stops DNS-rebinding pages). Set `--host-check=false` only when an authenticating proxy is the only thing that can reach the server, as in the Helm chart. | `true` |
| `--oidc-issuer`, `--oidc-client-id`, `--oidc-client-secret`, `--oidc-client-secret-file`, `--oidc-scopes`, `--oidc-redirect-url`, `--oidc-display-name` | OIDC configuration. Each falls back to the matching `AI_BEACON_OIDC_*` env var. See [Authentication](auth.md). | — |
| `--log-file <path>` | Override `$AI_BEACON_LOG_FILE`. | _(unset)_ |

### Behind a reverse proxy

The dashboard's live connections (the session list, notifications and terminals are WebSockets) only accept a browser page served from the dashboard's own address: the page's origin must match the `Host` the server receives. This stops a page on another site from opening your terminals through your browser.

Most proxies forward `Host` unchanged and need nothing more. The Helm chart's Ingress, Route and OpenShift OAuth Proxy keep it, and the [Hugging Face Space](auth.md#hugging-face-spaces) recipe sets `--allowed-origins` to the Space URL. With `--auth=proxy-header` the dashboard also answers only to the names in `--allowed-origins` (besides IP addresses and `localhost`), so list your public URL there; the Helm chart instead passes `--host-check=false`, because only its OAuth Proxy sidecar can reach ai-beacon.

If your proxy rewrites `Host` (for example to an internal service name), the dashboard loads but its live connections are refused with `403`. So are password sign-in and sign-out from a browser that sends no fetch metadata, which is every browser on a plain-HTTP address other than `localhost`: the login page or the account menu says the server refused the request, and the server log names the refused origin. Allow the public URL the browser uses:

```bash
ai-beacon server --allowed-origins https://ai-beacon.example.com
```

With `--auth=none` or `--auth=proxy-header` the dashboard also checks the `Host` it receives, so list the internal name the proxy rewrites to as well (the server log names any refused one), or pass `--host-check=false` when the proxy is the only thing that can reach ai-beacon:

```bash
ai-beacon server --auth=proxy-header ... \
  --allowed-origins https://ai-beacon.example.com,http://ai-beacon.internal:8080
```

#### Client IP behind a proxy

Sign-in attempts are rate-limited per client IP, and the server's request log shows that same IP. Behind a proxy, every request comes from the proxy, so pass `--trusted-proxies` with the proxy's own addresses to make ai-beacon read the client IP from `X-Forwarded-For`:

```bash
ai-beacon server --trusted-proxies 192.168.1.4/32
```

List only the proxies, not the network your users are on. ai-beacon reads `X-Forwarded-For` from right to left and skips every address inside the trusted ranges, so a range such as `192.168.1.0/24` that also covers your users makes their addresses look like proxies too: every sign-in is then counted against the proxy's address and all users share one budget. Entries with a port (`203.0.113.7:51234`) are accepted.

#### IIS Application Request Routing (ARR)

ARR passes the WebSocket compression offer (`Sec-WebSocket-Extensions: permessage-deflate`) that browsers and agents send on to ai-beacon, which accepts it, but ARR then fails to relay the compressed messages. Terminals connect and drop within seconds, reconnecting fails with HTTP 502, and agents show as disconnected even though connecting straight to the ai-beacon port works. Clear that header on the way in, so ai-beacon never compresses:

1. In IIS Manager, open **URL Rewrite** for the site, choose **View Server Variables** and add `HTTP_SEC_WEBSOCKET_EXTENSIONS`.
2. In the reverse-proxy rule that forwards to ai-beacon, set that server variable to `;` (ai-beacon reads it as no extensions offered):

   ```xml
   <rule name="ai-beacon reverse proxy" stopProcessing="true">
     <match url="(.*)" />
     <serverVariables>
       <set name="HTTP_SEC_WEBSOCKET_EXTENSIONS" value=";" />
     </serverVariables>
     <action type="Rewrite" url="http://ai-beacon-host:8080/{R:1}" />
   </rule>
   ```

Setting it on the rule every request goes through covers every WebSocket, browser and agent alike; plain HTTP requests are unaffected. To check, send a WebSocket handshake through IIS with `Sec-WebSocket-Extensions: permessage-deflate`: the `101 Switching Protocols` reply should carry no `Sec-WebSocket-Extensions` header.

For the client IP, keep **Preserve client IP in the following header: X-Forwarded-For** enabled under **Application Request Routing Cache → Server Proxy Settings** (the default) and pass `--trusted-proxies <IIS address>/32` (see [Client IP behind a proxy](#client-ip-behind-a-proxy)).

IIS logs each request's query string by default, so sign in with the login form rather than the `?token=` link, which would write the password into the IIS logs.

## Helm values

The Helm chart's [`README.md`](../charts/ai-beacon/README.md) is the source of truth — auto-generated from `values.yaml`, it covers every value with its default and full description. Don't duplicate it; consult it directly.

A few footguns worth surfacing here:

- **`replicaCount` must stay at `1`.** Session state is in-process; multiple replicas shard sessions across pods and break dashboards/terminals. Horizontal scaling is not currently supported.
- **`persistence.enabled=true` is required when auth values are auto-generated.** Without a volume the auth token regenerates on every restart and silently invalidates installed agent hooks. The chart leaves the PVC behind on `helm uninstall` (`helm.sh/resource-policy: keep`) so credentials survive a reinstall.
- **`oauthProxy.enabled=true` requires `allowedUsers`.** Without an allowlist the proxy admits every cluster user with OAuth access. See [Authentication § OpenShift OAuth Proxy](auth.md#openshift-oauth-proxy).

## Config file (`config.toml`)

`ai-beacon install` writes to `<data-dir>/config.toml`. The agent and server also read it at startup. You rarely need to edit it by hand — use it to persist values you'd otherwise re-export on every session.

```toml
url         = "https://ai-beacon.example.com"
token_path  = "/Users/you/Library/Application Support/ai-beacon/token"
binary_path = "/Users/you/.local/bin/ai-beacon"

# Single base directory (legacy):
# projects_dir = "/Users/you/projects"
# Multiple base directories (path-list semantics, but as a TOML array):
projects_dirs = ["/Users/you/work", "/Users/you/oss"]

# Jira as an issue source for the Implement issue mode. The token is a
# *path*, never the value: it is read at spawn time and never handed to the
# agent process. Omit jira_email on a Data Center instance (Bearer PAT).
# jira_url        = "https://acme.atlassian.net"
# jira_email      = "you@example.com"
# jira_token_path = "/Users/you/Library/Application Support/ai-beacon/jira-token"

[workflow.implement_issue]
prompt = """
Implement this issue: {issue_url} ({issue_title}).
Ask before coding.
"""

[workflow.review_pr]
prompt = "/mn-review {pr_url}"
```

`[workflow.*]` sections override the built-in workflow prompt templates — see [GitHub integration § Workflow prompts](github.md#workflow-prompts).

### Multiple dashboards

Hook events (SessionStart/Stop/Notify/StatusLine) can fan out to additional dashboards in parallel by adding `[[dashboard]]` entries. The top-level `url` / `token_path` remain the **singleton** (the dashboard `ai-beacon install`, the session wrapper, and `ai-beacon heartbeat` work with). Secondary dashboards receive **heartbeats only** — they observe the live session metadata (model, tokens, context %, state, task, branch, PR) but cannot attach a terminal, spawn, kill, or rename the session.

```toml
url        = "https://butler.example.com"
token_path = "/Users/you/.config/butler/token"

[[dashboard]]
url        = "http://localhost:8080"
token_path = "/Users/you/Library/Application Support/ai-beacon/token"

[[dashboard]]
url        = "https://company.example.com"
token_path = "/Users/you/.config/company/token"
```

Each entry needs its own dashboard URL and a readable `token_path`. Entries with a missing or unreadable token file are skipped with a warning at hook time — secondaries are never posted unauthenticated. Duplicate URLs (case difference, trailing slash) fold to a single target.

## Data directory layout

Every `ai-beacon` command (the server, `session`, `install`, and the installed hooks) uses the same data directory. That is where the agent finds `config.toml`, and so your dashboard URL and auth token. The first of these that applies wins:

1. `AI_BEACON_DATA_DIR` (or `--data-dir` on `ai-beacon server`). It must be an absolute path; a relative value is rejected with an error. `~` is expanded only by your shell, so write the full path in a quoted value, a `.env` file, or a Docker `-e` flag.
2. `$XDG_CONFIG_HOME/ai-beacon`, when `XDG_CONFIG_HOME` is set (on any OS).
3. The platform config directory: `~/.config/ai-beacon` on Linux, `~/Library/Application Support/ai-beacon` on macOS, `%AppData%\ai-beacon` on Windows.

The container image sets `AI_BEACON_DATA_DIR=/data`.

The directory holds:

| Path | Contents |
|------|----------|
| `config.toml` | Persisted CLI configuration (see above). |
| `token` | Agent bearer token (file mode `0600`). Read by the server on boot; written by `ai-beacon install`. |
| `jira-token` | Jira API token, if you point `jira_token_path` here. Create it yourself with mode `0600`. |
| `password` | Browser login password (file mode `0600`). Server-side only. |
| `logs/` | Log files named with a bare filename in `--log-file` or `AI_BEACON_LOG_FILE`. Nothing is written here unless you set one. |
| `sessions/` | Per-session metadata (`agent-session-<id>.json`), plus captures from `--capture-bytes-auto-routed`. A session's metadata is deleted when the session ends. When its process is gone without ending it (a crash, a kill, an opencode that exited before its sessions could be ended), it is deleted at the next `ai-beacon session` start or the next time an opencode started without the wrapper quits (with opencode 2's default background service, when an opencode window quits or that service stops). Files with no process recorded, such as a Claude Code session's started without the wrapper, are only deleted by the session's own end. |
| `sessions/agent-session-<id>.deleted` | Written when you delete an opencode session that ai-beacon's plugin reports on its own (one started without the wrapper, or any session in opencode 2's background service), so a late update from that opencode does not bring its card back. Deleted once that opencode has exited, at the next `ai-beacon session` start or the next time an opencode started without the wrapper quits (with opencode 2's default background service, when that service stops). |
| `sessions/metadata.lock` | An empty file (mode `0600`) that ai-beacon's hook commands and the session wrapper lock while they update a session's metadata, so updates running at the same time don't overwrite each other. It stays in place; deleting it is harmless while no session runs. On a filesystem that does not support file locks, the updates go on without it. While a process that is stopped or stuck holds it, each update waits 2 seconds and then goes on without it, so updates made meanwhile can overwrite each other again; each logs a warning to the log file, if one is set (`AI_BEACON_LOG_FILE` or `--log-file`). |
| `sessions/dashboard-<hash>.down` | Written when a heartbeat to a dashboard times out, holding the time, and deleted by the next heartbeat to it that gets through. For a minute after it is written, an opencode hook with another of its session's updates queued behind it skips that dashboard. A dashboard that is down then delays the updates every other dashboard gets by about one timeout per burst of updates, instead of one per update; the burst's first and last updates always try it. A dashboard you remove from the configuration leaves its file behind; deleting it is harmless. A `dashboard-<hash>.down.tmp-*` file beside it is a mark whose write was cut off; the next mark removes it after a minute, and deleting it is harmless too. |
| `sessions/agent-session-<id>.opencode.token` | An opencode session's agent token for its messaging tools, the file `AI_BEACON_AUTH_TOKEN_FILE` points at (file mode `0600`). Deleted when the session ends; after a crash or a kill, deleted at the next session start once the crashed wrapper's process is gone. A Claude Code session's `agent-session-<id>.mcp.json` (its `--mcp-config` file) holds the token the same way and is cleaned up the same way. |
