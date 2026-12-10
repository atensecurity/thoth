# Changelog

All notable changes to `thoth` and `thothctl` are documented in this file.

## 0.4.4 - 2026-12-10

This release is about the day a machine's API key stops working. The Claude Code hook now says that its key was not
accepted, where it gave a generic error, and warns before the key expires. `thoth hook doctor`, `thoth health`,
`thothctl api-keys list` and the enterprise kit's checks report how the key stands, so an administrator can see an
expiry coming across a fleet. A call made with a key that is not accepted is still blocked: nothing here lets a call
through. Some output, some exit codes and two recorded reason codes change: read Changed before you upgrade a fleet or a
script. Nothing in this release needs a newer platform than 0.4.3 did (v0.6.50 for the commands that release added).

### Fixed

- **The Claude Code hook says when its key was not accepted.** An API key expires 90 days after it is created unless
  it was given another lifetime, and it can be revoked. Until now the hook then blocked every tool call with "Thoth
  could not get a decision from the enforcer (enforcer_http_error)", which pointed nowhere. It now says: "this
  machine's Thoth key was not accepted (it may have expired or been revoked), so the call was not run. Ask your Thoth
  workspace admin for a new key, then retry." The message is the same for an expired, a revoked and an unknown key,
  because Thoth answers all three alike; when the key was delivered with its expiry date and that date has passed, the
  hook adds the date. A key that is not accepted for one call (for example it was issued for another agent), and a
  sign-in that has expired, have their own messages. The call is still blocked in every case: nothing here lets a call
  through. The reason recorded with such a call changes too: see Changed.
- `thoth health` reports a key as expired from the moment its expiry time passes, not a day later.
- `thothctl proposals` printed the wrong hint with some errors. It chose the hint by looking for the digits of an HTTP
  status anywhere in the error text, which includes the address it called, so an address that happened to contain
  `403`, `404`, `409` or `503` could turn one error into the hint for another. The hint now follows the status the
  platform returned.

### Added

- **A warning before the key expires.** During the last tenth of a key's life (the last 9 days of a 90-day key) Thoth
  attaches a warning to each decision. The hook now reads it, records it, and writes one line to stderr, at most once a
  day and only on a call that goes ahead: "Thoth: this machine's key expires in about 8 days (on 18 December 2026).
  Tool calls are not affected yet. Ask your Thoth workspace admin for a new key before then." It never blocks a call
  and is never added to a blocked one.
- **The key's expiry date can travel with the key.** A key file may carry the date beside the key:
  `{"api_key": "...", "expires_at": "2027-03-10T00:00:00Z"}`. The date is not a secret and is optional. With it, the
  hook's notice starts 14 days ahead, and `thoth hook doctor` and `thoth health` report the days left. Releases before
  this one ignore the field.
- **`thoth hook doctor` and `thoth health` report how the key stands**, from what the machine has recorded:
  `ok`, `expiring` (14 days or fewer, or Thoth has warned), `expired`, `rejected` (Thoth refused the key at the hook's
  last call) or `unknown` (no date came with the key). `doctor` prints a `key:` line, warns for `expiring`, and fails
  for `expired` and `rejected`. `thoth health` prints an `api_key:` line, and `--json` adds `key_state`,
  `expiry_source` and `last_rejected_at` to the `api_key` object; no field is removed. Neither command sends the key
  anywhere, so neither can confirm that a key Thoth has not yet refused is still good. The record is
  `~/.thoth/hook-key-state.json`, which holds dates only.
- **`thothctl api-keys list` shows each key's expiry and the days left**, and marks a key with 14 days or fewer to go.
  `--json` keeps every field the platform returns and adds `days_left`. `thothctl api-keys create` prints `days_left`
  under `expires_at`.
- **The enterprise kit delivers and reports the key's expiry.** `make-team-key-pkg.sh --expires-at <date>` installs the
  date beside the team key as a root-owned file, `deliver-thoth-credentials.sh` copies it into each user's key file,
  and `thoth-verify.sh`, `Thoth-Verify.ps1` and the Jamf extension attribute report a `key=` field with three new
  statuses: `key-expiring` (exit code 16), `key-expired` (17) and `key-rejected` (18). The date is optional: a machine
  whose key came without one verifies as before and reads `key=unknown`. `untrusted` means what it did.

### Changed

- `thoth health` treats a key as due for rotation 14 days before it expires, where it was 7
  (`THOTH_API_KEY_ROTATE_WITHIN_DAYS` still sets another period). With the API key gate required, a key the hook saw
  refused fails the gate, as an expired key does.
- `thothctl api-keys list` without `--json` prints one readable block for each key where it printed the platform's
  JSON. What to do: a script that reads this command's output must pass `--json`, which keeps every field it had.
- `thoth hook doctor` exits 1 when the key's recorded expiry date has passed or the hook saw the key refused, where it
  exited 0 if everything else was in order. What to do: nothing if you treat a failing `doctor` as a machine that
  needs attention, which this one does.
- The enterprise kit's `thoth-verify.sh` and `Thoth-Verify.ps1` exit 16, 17 or 18 for a key that expires soon, has
  expired or was refused, where they exited 0, and their status line and the Jamf extension attribute gain a `key=`
  field. A machine whose key came without an expiry date, and that Thoth has neither warned nor refused, verifies as
  before. What to do: if your device management tool treats any exit code other than 0 as a failed machine, decide
  how it should show 16 (the key still works and needs replacing soon), and expect a new field if you parse the line.
- A decision that could not be fetched because the credential was refused is recorded with the reason
  `enforcer_credential_rejected` (HTTP 401) or `enforcer_credential_not_authorized` (HTTP 403), where it was
  `enforcer_http_error`, by the hook, the MCP proxy and the gateway. Other HTTP errors keep `enforcer_http_error`. What to do: an alert or a search
  that matches `enforcer_http_error` to find refused keys must also match the two new reasons.

### Known limits

- **The daily "expires soon" line may not be seen.** The hook writes it to its stderr on a call that goes ahead, and
  whether Claude Code shows a hook's stderr for such a call depends on its version and mode. Aten has not observed the
  line in a running Claude Code. Rely on `thoth hook doctor`, `thoth health`, `thothctl api-keys list` and the kit's
  statuses for the warning, not on anyone seeing the line.
- **Nothing in this release has been exercised on a managed Mac under a device management tool.** The hook's
  messages, the key record and the kit's statuses are checked by automated tests, the kit's with stand-in commands;
  none has been run on a Mac enrolled in Jamf or another MDM, with a real key that expired or was revoked, and
  `Thoth-Verify.ps1` has not been run on Windows. Try it on a test group before a fleet.
- The hook cannot tell an expired key from a revoked or an unknown one, because Thoth gives the same answer for all
  three. It names the expiry only when the date was delivered with the key.
- The checks know a key's expiry only when the date was delivered with the key or Thoth has started to warn (the last
  tenth of the key's life). A key delivered without a date reads `unknown` until then, and a key revoked early reads
  `ok` or `unknown` until that user's hook next asks for a decision.
- `rejected` is recorded by each user's own hook, in that user's home directory. A check that runs as another account
  (root during inventory) sees it only by running `thoth health` as that user, which the Jamf extension attribute and
  `thoth-verify.sh --user` do.
- The limits listed for 0.4.3 below still apply.

## 0.4.3 - 2026-12-09

Requires platform: v0.6.50

This release adds `thothctl` commands for proposals, the organisation enforcement floor and an agent's effective mode,
shows a held call in full before you approve it, and hardens the Claude Code hook: its protections can no longer be
switched off from the environment, it counts towards the agent's activity, and it labels writes to places that run
code later so the enforcer can hold them. That label is best effort and has known gaps: read Known limits before you
rely on it. The new commands and the label need a platform at v0.6.50 or later; against an older platform the hook
works as before and the new commands fail (see Known limits).

### Added

- `thothctl org floor get`, `org floor set --mode enforce [--yes]` and `org floor remove` read and change the
  organisation enforcement floor: every agent must run in `enforce`, or the workspace is open. `set` sends the saved
  exceptions back unchanged, and needs `--yes` when agents in observe would start enforcing (it names them). An API key
  can run `set`; `remove` needs a signed-in org admin with a recent second factor, and the platform refuses a key. A
  refused request says what to do for each of 403, 404, 409 and 503, and `--json` prints the platform's response
  unchanged. It needs a platform that has the organisation floor routes.
- `thothctl agents effective <agent>` prints the mode an agent really runs in, the layer that decided it, whether the
  floor locks it, why, and the exception id when an approved exception applies. `thothctl agents list` and
  `agents get <agent>` show the stored mode beside the effective mode, and what decided it. Their `--json` output keeps
  `enforcement_mode` as stored and adds `effective_mode`, `mode_source` and `locked`.
- `thothctl proposals list [--agent-id <id>] [--state <state>] [--include-queued] [--limit N] [--json]` and
  `thothctl proposals show <proposal-id>` read the proposals Thoth remembers: what it recommends from what an agent did.
  In this release a proposal is a tool-class recommendation (the tools that only read and could be confirmed as read,
  and the tools that need a person's look), and each has an id (`prop_` and 24 hex characters), a state and, once
  decided, who decided it and when. Tool names and reasons printed are cleaned of control characters and terminal
  escape sequences. It needs a platform that has the proposals routes. This replaces the earlier
  `proposals list --agent-id <id> --days N` and `proposals show --agent-id <id> --tool <name>` forms, which were never
  released.
- `thothctl proposals accept <id> [--class <class>[,<class>...]] [--scope-revision N]`, `proposals decline <id>
  [--reason <text>]` and `proposals snooze <id> --until <time>` (an RFC 3339 time, or a length such as `12h` or `3d`).
  Each is a signed-in admin's step and needs a recent second factor; an API key is refused before anything is sent. Each
  shows what it will do and needs `--yes` or a typed confirmation. Accept previews the tool declaration for that tool and
  agent (it may add classes to the recommended ones, never drop one) and commits that preview with its digest, so
  nothing is declared before the commit. Decline remembers a no, and snooze hides the proposal until the time; neither
  changes a declaration, a policy or an agent's mode. Accept needs the agent and tool selected in the dashboard first,
  and `--scope-revision` is the revision the dashboard shows.
- `thothctl api-keys create --permission key_issuer` (and `api-keys authorize --permission key_issuer`). A key with
  `write` can no longer create or rotate keys unless it also holds `key_issuer`, and only a signed-in organization admin
  can create a key that holds it: `thothctl api-keys create --organization --permission write --permission key_issuer`.
  A key can only create keys with no more authority than its own (`execute` keys are always allowed) that do not
  outlive it. The platform enforces this; this release only lets the CLI request the permission.

### Security

- The hook no longer reads `THOTH_DATA_HANDLING_LOCAL_SCAN`. The local scan of withheld tool arguments is on unless the
  hook's own arguments say off, and a project settings file sets the environment the hook runs in, so a variable could
  only have switched the scan off. To turn it off on purpose, run `thoth hook install claude-code
  --data-handling-local-scan off`, which writes the flag into the hook's arguments (a managed settings file can carry
  it). An administrator can require the scan with `"require_local_scan": true` in the hook policy file; it can only add
  the scan. The Jamf, Intune and Linux kit now writes `--data-handling-local-scan on`. What to do: nothing, unless you
  relied on the variable to turn the scan off.
- `thoth hook doctor` prints the effective local scan and where it comes from, warns when an environment variable or a
  settings `env` block tried to change it, warns when a credential variable is in the environment or in a settings
  `env` block (the model's own shell inherits both), and warns when `~/.thoth/proxy_api_key.json` or `~/.thoth` is open
  to other users. A warning does not fail the check.
- The hook refuses more of the commands a model reaches for to read a credential or the environment (`printenv`, a
  bare `env`, `set`, `export -p`, `declare -x`, `ps e`, `/proc/<pid>/environ`, `$THOTH_API_KEY`, `${!name}`, and
  interpreters that read the whole environment), follows every option of a wrapper such as `sudo` or `xargs` both
  ways, and checks every path-shaped string of a tool it has no name for, not only the file tools. This is a best-effort
  layer and cannot be complete; the control is that the credential is not in the environment of the model's shell. It can
  refuse a harmless command: `env -i ls` and `which env` are refused.
- A process that holds the session history lock can no longer keep the hook past its timeout: the hook waits at most
  1.5 seconds and blocks the call.
- `ps`, `claude --version` and the `thoth` binary that `doctor` resolves no longer inherit the hook's secrets.
- The Claude Code hook labels a call that writes to a place that runs code later: a git hook, a shell start-up file
  (`.zshrc`, `.bashrc`, `.profile`), `.envrc`, an MCP or Claude Code configuration (`.mcp.json`, `.claude/hooks`,
  `.claude/skills`), SSH `authorized_keys`, a package manager's configuration (`.npmrc`, `.pypirc`), a scheduled or
  service unit, or a CI workflow. It covers the file tools (`Write`, `Edit`, `MultiEdit`, `NotebookEdit`) and shell
  commands that write to one (a redirect, `tee`, `cp`, `sed -i`, `curl -o`, `crontab`, `launchctl load`,
  `git config core.hooksPath` and similar). The label is `metadata.persistence_write` on the request, so a
  data-handling mode that hashes or redacts every argument does not hide it. The hook itself never refuses such a
  call and sends nothing else new: the enforcer decides, holding the call for a person in enforce mode and recording
  it as would-have-held in observe mode. A hook that does not send the label (0.4.2 and earlier) loses nothing it had.
  The enforcer side ships with the platform and an older enforcer ignores the label. The label is best effort: read
  Known limits below, and "Writes to a place that runs code later" in the hook documentation.

### Changed

- `thothctl approvals get --approval-id <id>` now prints what the held call would do: its preview (the whole call when
  short, else its start and end), where it looks risky, how much is not shown, and a digest. `--full` prints the whole
  call, masked. Control characters, escape sequences, bidirectional overrides and zero-width characters in a call are
  shown as `⟦U+XXXX⟧` and never reach your terminal as themselves.
- `thothctl approvals resolve --decision approve` reads a held call before it approves it. A call whose preview was
  shortened is printed in full, and you confirm that you read it by typing the first eight characters of its digest, or,
  with no terminal, by passing `--reviewed-digest <digest>` from `approvals get --full`. The digest sent is the one the
  server stored for the call just shown. A short call needs nothing extra, and `--decision deny` never does. A call too
  long to read even in full cannot be approved: deny it, or change the rule that holds it. A server that does not send
  the full call is not trusted to approve blind: the command points you to the dashboard. The platform enforces the
  digest once its `THOTH_REQUIRE_REVIEWED_DIGEST` setting is on; until then the command still shows the whole call first.
  What to do: a script that approves held calls without a terminal must now pass `--reviewed-digest` for a call whose
  preview was shortened, and `--reviewed-digest` with `--decision deny` is an error.
- The Claude Code hook names itself on every request it sends (`metadata.client = "claude_code_hook"`), in both the
  shared and the dedicated runtime. The enforcer reads the name only to record the decision, so the agent's call count,
  sessions and last seen move for hook agents; it plays no part in whether a call is allowed, held or blocked. Nothing
  else the hook sends changes. Counts for a hook agent begin from the hook version that sends the name: a hook
  installed from 0.4.2 or earlier is not counted in the agent list until it is upgraded, though its decisions still
  appear in the activity feed and the observe summary. The enforcer side ships with the platform, and an older
  enforcer ignores the name.

### Known limits

- **The `persistence_write` label is best effort. It is not containment.** The hook reads the text of one tool call and
  marks it when that text writes to one of the listed places. A write it misses is not held, which is where you were
  before the label; nothing else gets weaker. Do not count on it to stop a determined or a cleverly worded write.
- What the label cannot see: a link, a directory or a file that an earlier tool call made; a shell alias or function;
  anything a script or program that the command runs writes for itself; and a place that is not on the list.
- Programs passed as text (`awk`, `perl`, `ruby`, `python`, `node` and script files) are searched for the listed places
  as plain text only. The hook does not work out what such a program writes.
- A PowerShell or Monitor command line, and a shell command longer than the hook's parse limit, never get the label.
- Forms a review found that the label still misses, not fixed in this release: a `sed` `a`, `i` or `c` text line that
  ends in a backslash; a `sed` label followed by another command on the same line; `git clone`, `fetch`, `pull`,
  `ls-remote` or `push` given a program to run with `--upload-pack`, `--receive-pack`, `--exec` or `-u`, or a
  `-c key=value` joined to another option; `su` and `runuser` with `--session-command`; `sftp` options (`-R` is read
  as taking no value, so what follows it is misread); and a variable among the options of `ssh`, `scp` or `sftp`.
- Commands that have not been checked at all for this label: `split` and `csplit` output names, `file -C`, `dd`
  beyond `of=`, `find -fprint` and `-fls` beyond the plain text search, `zip` and `7z a` output archives, `git -c`
  keys beyond the ones listed in the documentation, other `git` subcommands (`bisect`, `gc`, `filter-branch`,
  `format-patch -o`, `bundle`), `sudo -s` and `su -s`, the options of `setsid`, `stdbuf`, `xargs`, `parallel` and
  `nohup`, and shell builtins and functions.
- The label can also hold a harmless call. Known cases: `env GIT_...=... git` with a command that writes, any `ssh`,
  `scp` or `sftp` option outside a short known set, a `cd` or a `GIT_*` value only known at run time on a line that
  writes, and a `sed` script with a command letter the hook does not know. Each costs one approval in enforce mode and
  is never a refusal.
- On Windows the label does less. PowerShell tool calls never get it. A Git Bash path that is not a drive (`/tmp`,
  `/home`, `/usr`) and a network path (`//server/share`) are not looked up on disk, so a recursive copy from one, or a
  link under one, is judged by its text alone. The hook reads the home directory from `HOME` only; if Claude Code
  starts it with `USERPROFILE` and no `HOME`, a copy into `~/` is not recognised as a copy into the home directory.
  The label's Windows behaviour is checked by automated tests on a Windows build machine only: it has not been run on
  a Windows computer with Claude Code. Drive paths (`C:/Users/...`, and `/c/Users/...` in Git Bash) are looked up on
  disk, and a copy or move to a drive path is labelled, as of this release; no earlier release sends the label at all.
- The label does nothing until the platform's enforcer reads it (v0.6.50 or later), and it only adds a hold in enforce
  mode or a would-have-held record in observe mode. It never refuses a call and never quarantines an agent.
- The hook's refusal of commands that read a credential or the environment is also a best-effort list and cannot be
  complete. The control is that the credential is not in the environment of the model's shell.
- `thothctl approvals resolve` sends the digest of the call you read, but the platform refuses an approval without
  one only when its `THOTH_REQUIRE_REVIEWED_DIGEST` setting is on.
- `thothctl proposals accept` works only for an agent and tool already selected in the dashboard, and proposals in
  this release are tool-class recommendations only.
- Against a platform older than v0.6.50 the `org floor`, `agents effective` and `proposals` commands fail with a 404,
  and the hint printed with it ("no such agent is registered", "no such proposal") is wrong in that case: the platform
  does not have the routes yet.

## 0.4.2 - 2026-12-05

This release makes `thoth hook install` and `thoth hook doctor` tell you up front when the Claude Code hook could not
reach an enforcer, and adds `--runtime shared` for workspaces on Thoth's shared trial and self-serve runtime. `thothctl`
has no command changes. Read Known limits before you use the shared runtime.

### Added

- `thoth hook install claude-code --runtime shared` writes `--runtime shared` into the hook's arguments for a workspace
  on Thoth's shared trial or self-serve runtime. The hook then sends to `https://api.atensecurity.com`, the host
  compiled into the binary, instead of `enforce.<tenant>.<apex-domain>`; nothing in the environment, the settings or the
  tenant changes that host, and the hook never falls back from one runtime to the other. `--runtime dedicated`, the
  default, is the behaviour of 0.4.1 and removes the argument. `shared` cannot be combined with `--apex-domain` or
  `--trust-bundle`. The hook refuses it on a machine that holds an Aten trust bundle for the tenant (a customer-hosted
  stack always has one), when the file at the bundle location cannot be read as a bundle, and when an administrator
  `hook-policy.json` does not allow the default apex domain.
- When the shared runtime refuses a call, the hook still blocks it and says why in plain words: the agent is not
  registered yet, the evaluation has ended, there is no active workspace, billing is paused, or the key does not cover
  the agent. The agent (`claude-code`, or the one named by `--agent-id`) must be registered in the workspace before
  its first call.
- `thoth hook doctor` prints `runtime: shared` or `runtime: dedicated`, and checks the host the hook will use.

### Changed

- `thoth hook install claude-code` now checks, before it writes anything, that the enforcer host the hook will use
  resolves from this machine, and refuses to write a hook that would block every tool call. `--skip-reachability-check`
  writes it anyway. It checks only when `THOTH_TENANT_ID` is set, against `--apex-domain` if you give one and the
  default domain otherwise. If the host resolves but a TLS handshake fails, it warns and still writes the hook. No
  credential is read or sent by the check.
- `thoth hook doctor` probes the same host (a lookup and a TLS handshake, no credential) and exits non-zero when it
  does not resolve or cannot be reached. It reads the tenant from `THOTH_TENANT_ID` in your shell, else from the
  `env` block of the settings file that holds the hook; when it finds none it says so and does not check.
- A tool call that fails with `enforcer_transport_error` now ends with "Run `thoth hook doctor` to check whether the
  enforcer host can be reached."

### Known limits

- The shared runtime mode was checked on 5 December 2026 against the live shared runtime with the released 0.4.2
  binary on macOS: a new agent registered in observe mode had its calls recorded and allowed. The check fed the hook
  its tool-call payloads directly, not through a Claude Code session, and did not cover Linux or Windows.
- On the shared runtime the hook sends no endpoint or fleet identity, so per-device quarantine does not apply to it.
  The workspace kill switch, agent quarantine and session isolation still do.
- `--runtime shared` is for Thoth's shared runtime only. A customer-hosted or dedicated stack keeps the default,
  `dedicated`, with its own `enforce.<tenant>` host.

## 0.4.1 - 2026-12-02

This release adds the `thothctl agents baseline` commands and changes how `thothctl evidence pack download` reads
evidence packs. Update before you use either against a current Thoth platform.

### Added

- `thothctl agents baseline status`, `report`, `start`, `freeze`, `accept`, `decline`, `settings` and `stop` run the
  behavioural baseline for one agent from a terminal. Accepting and declining name the revision and the report hash
  you reviewed, and need a signed-in organization admin with recent MFA (or, on a keyless stack, a fresh sign-in from
  your identity provider). An API key can only change the deviation settings and is refused before any request is
  sent. Accepting a baseline applies no rule and never switches an agent to enforce.

### Changed

- `thothctl evidence pack download` reads each part from your Thoth API with your own credential, so a
  download no longer goes through a link to cloud storage. It needs a Thoth platform that serves pack
  parts; an older `thothctl` cannot download packs from it, so update (`thothctl update`) first.

## 0.4.0 - 2026-11-28

This release adds the Claude Code hook, the customer-hosted MCP gateway mode and `thothctl` commands for held policy
bundle changes, and changes several behaviours (search this section for "Upgrade note"). Read Known limits before
using a customer-hosted endpoint.

### Security

- When Thoth answers `MODIFY` for a call whose arguments the proxy withheld, the proxy no longer
  forwards the call: it returns a policy error (`modified_arguments_not_applicable`), because the
  rewrite was decided without the real values.
- **Upgrade note: the proxy no longer passes Thoth credentials to a stdio upstream server under any environment
  policy.** Before, only `THOTH_CLEAN_ENV=1` withheld them, and `THOTH_CHILD_ENV_ALLOW` could re-add them. Now every
  `THOTH_*` variable whose name contains `KEY`, `TOKEN`, `SECRET`, `BEARER` or `CREDENTIAL`, every `THOTH_*_FILE`
  variable and `THOTH_MCP_GATEWAY_SETTINGS_JSON` is withheld whatever the allow list says. An upstream that relied on
  receiving such a variable no longer does.
- The hook refuses a `THOTH_TENANT_ID` that is not one plain DNS label (lower-case letters, numerals and
  hyphens, at most 63 characters, no dots, `@`, `/`, `#`, `:` or `xn--`) under every apex, the default
  included, before any URL is built or credential read, and the enforcer and GovAPI URLs are built in one
  place that checks the host the URL really has (a tenant such as `evil.com/#` could otherwise move it).
- `thoth gateway` does not log settings text. A rejected upstream is reported by its position and a fixed reason, so an
  invalid upstream name is not repeated in a log line, and a settings file's unknown top-level key is reported by position
  only.

### Added

- A custom apex can be used once Aten signs a trust bundle for your tenant. The hook embeds Aten's two public keys
  (`aten-hook-trust-a` and `-b`; two, so Aten can roll one without a new release), verifies the bundle against them,
  and enforces its leaf-key pins. A bundle signed by any other key, or naming an unknown `key_id`, is refused and the
  hook blocks the call (exit 2).
- `thoth gateway` is the customer-hosted MCP gateway: `refuse_all` (the default; it answers `/healthz` and refuses
  everything else) or `serve` for `remote_mcp` upstreams with a static credential, which forwards the enforcer's signed
  decision receipt (`require_receipt`, on by default). See `docs/deployment/customer-hosted-mcp-gateway.md`.
- `thoth gateway` serve mode can take its settings from `THOTH_MCP_GATEWAY_SETTINGS_JSON` instead of
  `--settings-file` (exactly one of the two; both or neither stops startup). The value goes through the same parser,
  size cap (1 MiB, applied to the file too) and messages as the file, is parsed once and never re-read, is not
  printed, reports a rejected entry by its position and a fixed reason (not its content), and is not passed to stdio
  upstream child processes. Only three top-level keys are allowed: `upstreams`, `callers` and `require_receipt`.
  **Upgrade note:** text that is not JSON, is over the cap, is not an object with a non-empty `upstreams` list, has any
  other top-level key (a misspelled `callers`, for instance) or has an invalid entry stops startup with a non-zero exit
  for this source, rather than leaving a gateway that refuses every call and cannot recover. A settings file keeps
  starting the gateway on an unknown top-level key: the key is ignored and a warning gives its position, never its text.
- `thoth gateway` stops on `SIGTERM` or `SIGINT`: it stops accepting connections, lets in-flight requests finish for
  `THOTH_GATEWAY_SHUTDOWN_DRAIN_SECONDS` (default 10, clamped to 0 to 60), then exits 0; a second signal exits at once.
- `thothctl api-keys create --kind mcp-gateway` with `--allowed-agent` and `--allowed-tool` issues the runtime key of
  the customer-hosted gateway with the agents and tools it may act for, checked against the server's rules before
  anything is sent.
- `thothctl governance bundle-changes list`, `show`, `approve` and `reject` handle policy bundle changes held for a
  person (a change made with an API key, a service or a system principal waits for a signed-in organization
  administrator with a second factor). `approve` needs the content hash that `show` printed, so a change that has since
  moved is refused, and needs `--yes` or a typed confirmation. `show` prints every field the approval hash covers
  (bundle ID, status, description, source address, assignments, enforcement mode and the policy text); a change whose
  policy text is not included (a remote source) is refused unless you pass `--allow-remote-source`, and a server that
  leaves a hashed field out makes `approve` refuse before sending anything. An API key is refused before anything is
  sent. Text from the server is escaped before it is printed.
- `thothctl settings secret-broker set --binding` accepts `upstream=NAME` (letters, digits, `-` and `_`, no `__`, at
  most 128 characters, checked before anything is sent), the form the preview prints for a gateway binding.
  `bindings` lists it, and changing other flags keeps it.
- `thothctl tools recommend`: per tool, Thoth's advisory recommendation (suggested classes, `STEP_UP` or
  `BLOCK`, risk and the reasons) from names, schemas and observed decisions, including tools seen only in
  recorded decisions such as Claude Code traffic. `--server` filters to one MCP server, `--format json`
  prints the recommendation fields (never a tool's description or schema), `--show-rules` prints each draft
  rule. `--apply-classes --tool <name>` declares classes for that ONE tool (no bulk form, no `--all`)
  through the same flow as `tools confirm`, so the same admin and recent-second-factor checks apply. It
  declares only classes the shipped profiles hold for approval (`execute`, `delete`, `bulk_operation`,
  `export`, `external_call`, `credential_access`), because a declared class a profile allows (`read`,
  `write`, `sensitive_data_access`) could move a held tool to allowed; those stay with
  `tools confirm`. It prints the expected effect first ("effect unknown" when it cannot tell; policy
  rules you added are not checked) and needs `--yes` or a `y` at a prompt; with no terminal and no
  `--yes` it refuses. `--dry-run` prints the effect and sends nothing. It never applies a rule. Names and
  reasons are cleaned of control characters before they are printed. Admin credential needed for
  recommendations.
- `thoth hook claude-code` checks Claude Code's built-in tools (`Bash`, `Edit`, `Write`, `Read` and the
  rest) and its MCP tools with Thoth before they run, as a `PreToolUse` hook. `ALLOW` adds no decision, so
  Claude Code's own permissions still apply; `STEP_UP` and `BLOCK` deny the call; any failure denies it. A
  `MODIFY` answer is also denied, with a message that the enforcer changed the call and the hook cannot apply
  a changed call, so it was not run. Shell commands are classified best-effort (`git_push`, `git_commit`,
  `http_post`, `package_publish` and similar); what it cannot recognise stays `Bash`. `thoth hook install
  claude-code` adds the hook to `.claude/settings.json` (or `--scope local`, `--scope user`, `--print`) without
  touching other settings. Calls reach Thoth only while the hook is installed. What it does and does not do:
  - It sends no session intent and no original request, so a call is never held back locally for lacking
    one. Write-like tool names go to the enforcer like any other call, and the enforcer decides them with the
    workspace's policy.
  - It does not refuse a call because of a file's name. A file whose name suggests sensitive data is decided
    by the enforcer, so the outcome depends on the workspace's policy and mode.
  - A Grep `path`, `glob` or `include` is checked even when it has the same value as the `pattern`, and a
    search rooted inside `~/.thoth` is refused as well as one above it.
- The hook always refuses a fixed list of exact secret stores (`deny_secret_store_path`), with no setting that
  allows one for a workspace: under a home directory, SSH private keys (`.ssh/id_*`, not `*.pub`),
  `.aws/credentials`, `.kube/config`, `.netrc`, `.npmrc`, `.pypirc`, `.git-credentials`, the two gcloud credential
  files, `.docker/config.json` and GnuPG private keys; `/etc/shadow` and `/etc/sudoers`; anywhere, `*.pem`,
  `*.key`, `*.p12`, `*.pfx`, `id_rsa*` and `.env` or `.env.<anything>`, except `.pub`, `.example`, `.sample` and
  `.template` names and key files under a conventional fixture directory (`test`, `tests`, `testdata`, `fixtures`,
  `examples`, `docs`). It reads the text of the path only (it never opens a file or follows a symbolic link) and is not
  data-loss prevention. The file tools (`Read`, `Write`, `Edit`, `MultiEdit`, `NotebookEdit`) are checked by the path
  they name, and `Grep` when its path is a store or a directory of stores. **For shell text it is best-effort**: it reads
  the common file-reading and copying commands, `curl` upload options, redirections and the command behind a wrapper
  such as `sudo` or `env`, but it does not see aliases, functions, scripts, interpreter one-liners, command
  substitutions, variables assigned earlier, `tar`, `zip`, `find -exec`, symbolic links, UNC share layouts other than
  the usual one or a command it does not list, and `Glob` is not checked. A backslash before a newline is removed
  before reading, and a tool is found by its base name with case folded (`/usr/bin/grep`, `GREP`), with `ggrep`, `ag`,
  `gawk` and similar read as the tool they stand for. The value of `--include`, `--exclude` and glob options of a
  search tool is a file-name pattern and is not read as a path, while `-f` and `--file` values are checked.
  **Command size, three tiers:** the check first looks at size. Up to 64 KiB the command is parsed in full. From 64 KiB
  to 256 KiB it is not parsed: its raw text is scanned, including store directories named to a search tool
  (`grep`, `rg` and similar) or a copy tool (`cp`, `scp`, `rsync`, `mv`), and the call is refused on a match,
  otherwise it goes on to the enforcer as an ordinary `Bash` call (`ls ~/.ssh` is allowed). Over 256 KiB the command is
  refused. The check has a one-second deadline (two seconds for the raw-text tier), and a call whose check does not
  finish in time is refused. **Upgrade note:** a command over 64 KiB gets no shell classification, so a tenant rule that
  denies a classified action such as `git_push` does not see it; the call gets the default `Bash` decision, which
  holds it for approval by default, instead of the rule's denial.
- `thoth hook install claude-code --wait-seconds N` (0 to 600, off by default; never read from the environment) lets the
  hook wait for a reviewer to resolve a held action instead of denying it. The call continues only when the hold is
  approved and is bound to this exact call (tenant, agent, session, tool and a digest of the arguments); every other
  outcome denies. The installer sets Claude Code's hook timeout to N + 30 s, the hook never waits within 30 s of it, and
  `hook doctor` reports a wait that does not fit, a missing `onFailure: block`, or a Claude Code older than 2.1.295.
- `thoth hook install claude-code --apex-domain <domain>` and `--trust-bundle <path>` write the arguments for a
  customer-hosted stack, so settings need no hand edit. They write arguments only and grant nothing: the hook uses a
  non-default apex only when it is `thoth.atensecurity.com`, the tenant is one DNS label, and a trust bundle that Aten
  signed for the tenant names that apex (verified before the credential is read; any failure exits 2). The hook client
  sends no credential over redirects, plain http or an environment proxy. An optional root-owned `hook-policy.json` can
  only narrow what is trusted. Format: `docs/product/claude-code-hook-trust-bundle.md`. **See Known limits: this does
  not work until a later release.**
- The hook enforces leaf-key pins for a customer-hosted enforcer. A trust bundle for a customer apex must list one to four
  `leaf` pins (SHA-256 of the certificate's public key); a bundle without pins, with a `root` or `intermediate` pin, with
  duplicates or with more than four is refused. The pin is checked during the TLS handshake, after the normal certificate
  checks, so a different key aborts the connection before any request or credential is sent and the hook exits 2 with a
  `pin mismatch` message. Chains are checked against the operating system's root store for a customer apex; redirects,
  environment proxies and session resumption are not used.
- `thoth hook doctor` and `thoth hook trust-bundle verify` verify the bundle, print the derived enforcer host, the pins
  and the days left (warning under 14, and on a single pin or a spare pin still listed 90 days after issue), read managed
  settings without changing them, and fail on an unknown, duplicated or invalid `--apex-domain`, `--agent-id` or
  `--trust-bundle`. `thoth hook verify-endpoint` connects without sending a credential and reports the key the enforcer
  presents, its certificate expiry and issuer, and whether it matches the bundle. It authorizes exactly as the hook does (admin policy and platform rules included), strips terminal control and bidi
  characters from anything taken from the certificate or server, and reports an unreadable certificate as an error.
- On a stack without a dashboard, such as a customer-hosted one, `thothctl approvals resolve` and the
  other commands that ask for a step-up now ask you to sign in again through your identity provider
  instead of failing. thothctl opens the sign-in link, waits up to five minutes for the authorization
  code, checks the new sign-in is yours, saves it over your `thothctl auth login` session and sends the
  command again once, with the same decision and note. A cancelled, timed-out or different-user sign-in
  is not retried and saves nothing. `thothctl auth step-up` does the same sign-in ahead of time on such
  a stack. Workspaces with a dashboard keep the browser step-up.
- `thothctl approvals list`, `get` and `resolve` print who decided, in what role and why, as the sentence
  Slack shows (`Sam Johnson (Reviewer) approved `payments.send` because "..."`), and keep expiry, created
  time and the held reason. The reason is withheld, with a note, for a workspace whose data handling is
  locked or whose lock cannot be read. Escape sequences (ANSI, OSC, hyperlinks) and all control characters
  are stripped from text people typed. Under `--json`, reviewer-typed text (`note`, `resolution_note`,
  `resolved_by_name`, `decisions[].reason` and `.name`) moves to `untrusted_reviewer_text` with
  `reviewer_text_untrusted: true`, and is withheld (`reason_withheld: true`) for a locked workspace. `--json --raw`
  keeps the API's own keys for scripts that need them; treat that text as untrusted data. **Upgrade note:** this
  changes `--json` output for these three commands.
- Local scan detects labelled medical record numbers and labelled dates of birth in tool
  arguments: two new `dlp` categories, `mrn` and `dob`, reported as a category and a count (the
  matched text is never kept or sent). A match needs a label next to the value: `MRN`, `medical
  record number`, `patient id` or `chart number` followed by an identifier; `DOB`, `date of birth`,
  `birthdate`, `birthday` or `born` followed by an ISO, numeric day-month-year or written-month
  date with a year from 1900 to 2026. A bare number or a bare date is not matched. These are
  pattern detectors: they have false positives (for example a UUID right after `patient id`) and
  false negatives (for example `user_dob`, two-digit years, or a year after 2026), and they make
  no compliance or PHI claim. The detector set's `ruleset_hash` changes to `9e7e25ec9d1f280b12f6006726cfc9efdaf5a0dc24585b08eb513e140ff3ae46`: workspace
  owners add it to `accepted_scanner_ruleset_hashes` before relying on a client that sends it. The email detector's quantifiers are now bounded (local part up to 64 characters, domain up to 253), so scanning long text is linear; an address whose local part is a single run of more than 64 letters or digits is no longer matched.
- `thothctl settings secret-broker get`, `bindings` and `set`: show the workspace's secret-broker
  settings, list the auth bindings (reference, host, header, agents, tools) and change them. A binding
  can carry an `id` and the `agents` and `tools` it is limited to. `set` changes only the flags given,
  replaces a list that is given, keeps the stored webhook, SIEM and PAM secrets, and refuses a
  `secret_ref` that looks like a credential before sending anything.
- `thoth doctor` reports the secret broker on the machine: whether brokering is on (counts only),
  whether a missing secret refuses the call, whether servers inherit the whole environment, and the
  settings file it reads. It never prints a reference, header or value.
- `thothctl settings data-handling set --locked true` locks a workspace's data handling for protected
  health information: arguments and prompts are then never kept as sent, and only Aten support can lift
  the lock. `--locked false` is refused before a request is sent. Needs a server that stores the field.
- `thothctl governance policies create` and `update` take `--argument-condition` (repeatable, at most
  five): a numeric check on a tool argument, for example `--rules '{"tool": "approve_expense"}'
  --argument-condition 'amount>100'`. Operators are `>`, `>=`, `<`, `<=` and `==`; add
  `,when-missing=no_match` to let a call without the argument through. A hold or block rule holds a
  call that omits the argument, sends a value that is not a plain number, or spells the name
  differently.
- `thothctl approvals approvers get`, `candidates` and `set` read and replace the list of people who
  can approve held actions on a workspace without Slack. `set` takes `--user-id` (repeat it) or
  `--user-ids a,b`, saves against the revision it just read so a concurrent change is refused instead of
  overwritten, and refuses an empty list unless you pass `--clear`. It needs a signed-in organization
  administrator; an API key is refused before anything is sent. Every command takes `--json`.
- `thothctl settings data-handling set` takes the local scan settings: `--accept-local-scan`,
  `--accepted-scanner-ruleset-hashes` (comma separated, or `--clear-accepted-scanner-ruleset-hashes`)
  and `--require-client-findings`. Only the flags you give change.
- `thoth run` can withhold values before they leave the machine. `--data-handling-tool-arguments`
  (`hash`, `redact` or `drop`) and `--data-handling-prompts` (`hash` or `drop`), each also read from
  `THOTH_DATA_HANDLING_TOOL_ARGUMENTS` and `THOTH_DATA_HANDLING_PROMPTS`, replace the argument values
  and the conversation text the proxy sees (request text, sampling context, tool output). Nothing is
  withheld unless you set one. `THOTH_DATA_HANDLING_SALT` keeps hashes stable across restarts (it is
  read from the environment only); without it each process uses a random salt. An invalid value
  stops startup. The request names what was applied in `data_handling`.
- With tool arguments withheld, the proxy scans the original arguments on your machine and sends
  `client_findings`: counts, categories, destination hostnames and recipient domains, never values,
  paths or the local part of an address. The scanner is `atensec-thoth-proxy` with ruleset
  `thoth-detectors.v1` (hash `9e7e25ec9d1f280b12f6006726cfc9efdaf5a0dc24585b08eb513e140ff3ae46`, which includes the
  medical record number and date of birth detectors above); add the hash to `accepted_scanner_ruleset_hashes` and
  turn on `accept_local_scan` for Thoth to rely on it. The detectors are a heuristic, not a compliance control.
  `--data-handling-local-scan off` (or `THOTH_DATA_HANDLING_LOCAL_SCAN=off`) sends no findings. A workspace with
  `require_client_findings` on holds calls from a proxy that withholds arguments and sends none.
- The proxy's own path checks are unchanged and still read the original arguments on your machine.
  Its wider list of sensitive file names is not sent as a finding.
- `thothctl settings recipient-policy activity` shows what the outside-recipient guard has done
  recently: how many actions it checked and flagged, how many it would have held (or did hold),
  why, which outside domains and agents account for them, and a few examples that link to the
  decision. `--days` sets the look-back (1 to 30, default 7) and `--json` prints the API
  response. It needs a workspace admin, and it records domains and counts only, never addresses.
  Use it in observe mode to see what enforce would hold before you turn it on.
- `thothctl governance policies replay` shows what a rule or overlay change would have decided
  over your recent captured decisions, without applying it. Give the change as a JSON file or on
  stdin (`--candidate-file`), and optionally `--agent-id`, `--since`, `--until` and `--limit`;
  `--json` prints the API response. It reports how many decisions would change and how, what could
  not be evaluated and why, and what the replay does not model. It is an estimate, not a sign-off,
  and an empty window is reported as nothing captured, not as zero changes. A rate limit says how
  long to wait.

### Changed

- **Upgrade note: MCP gateway: a leased secret must be 8 to 4,096 bytes after trimming.** A shorter or longer one is refused
  before the upstream is called (`lease_secret_too_short`, `lease_secret_too_long`, no value in any message). The
  workspace does not check the length when a binding is saved, so a secret outside the range binds and then fails on
  every call: check it before you bind (`docs/deployment/customer-hosted-mcp-gateway.md`).
- The proxy's log and response redaction now also covers a secret written by a JSON encoder that escapes only some
  characters: Go `json.Marshal` (`&`, `<`, `>`, U+2028, U+2029), Python `json.dumps`, PHP `json_encode` with the
  `JSON_HEX_*` flags, and a JSON text inside a JSON string. A secret such as `p@ss&word-9f3a1c77` echoed as
  `p@ss\u0026word-9f3a1c77` was not redacted before. One log write is now scanned and written only up to 32 KiB and
  ends with `[truncated]` when it is longer.
- A decision request over 4 MiB is now blocked on the machine before it is sent, and a request the enforcer refuses as
  too large (HTTP 413) is reported the same way: the call is blocked with the decision reason
  `enforcer_request_too_large` (and, in the Claude Code hook, a clear message and exit code 2) instead of a generic
  HTTP or transport error. Such a call was already blocked; use smaller tool arguments.
- **Upgrade note: scripts that parse the old default output of `thothctl tools list` must add `--json`.** It now prints a
  table (tool, server, status, classes, risk and suggested decision) instead of the raw JSON; `--json`
  prints the API response unchanged, as before.
- **Upgrade note:** when any secret-broker setting is on (enabled, strict endpoint mode, allowed hosts or auth bindings), a
  missing secret or a failed lookup now refuses the call instead of forwarding it without the header.
  `THOTH_SECRET_BROKER_FAIL_ON_MISSING_SECRET=false` restores the old behaviour and logs a warning.
- The proxy replaces a resolved secret value, and its base64 and URL-encoded forms, with `[redacted]` in its
  log lines, telemetry events, error responses and the tool output it sends for audit, and redacts
  credential-bearing header values under any `headers` object in those events.
- `THOTH_CLEAN_ENV=1` limits what a stdio upstream inherits to a base set plus `THOTH_CHILD_ENV_ALLOW`.
  `thoth wrap-config` turns it on for servers wrapped from now on (listing the variables already in the
  server's `env` block); existing entries are unchanged.
- Broker settings can be read from a workspace settings file named by `THOTH_SECRET_BROKER_SETTINGS_FILE`;
  `THOTH_SECRET_BROKER_*` variables still override it. The proxy does not fetch them from the workspace itself.

### Fixed

- `thothctl bootstrap` no longer sends `fail_on_missing_secret: false` when `--secret-broker-fail-on-missing-secret`
  is not given. The field is left out, so the proxy's fail-closed default applies.

### Known limits

- **A custom apex needs a bundle Aten signs for your tenant.** Without one the hook fails closed (exit 2).
  `--apex-domain`, `--trust-bundle`, leaf-key pins and `verify-endpoint` against a custom apex all depend on it. The
  default apex needs none.
- The secret-store list and the shell classification in the hook are best-effort for shell text, as described above.
  They are a guard against common mistakes, not a sandbox, and not a data-loss-prevention or compliance control.
- The local `mrn` and `dob` detectors are pattern matches with false positives and false negatives.

## 0.3.16 - 2026-11-07

Release of the macOS runtime (`thoth` and `thothctl`) for Apple Silicon and
Intel, and of the Linux runtime for x86_64 and arm64 (`install.sh` installs it).
Windows artifacts are not included and remain at v0.3.6.
`thoth update` and `thothctl update` now verify a signature before they install, so this is
the release to update to first: versions up to 0.3.15 update to it as before, and from 0.3.16 on
every update is verified.

### Security

- `thoth update` and `thothctl update` now require a detached Ed25519 signature of
  `checksums.sha256` (`checksums.sha256.ed25519`, published with each release) and verify it
  against public keys compiled into the binary before they trust the checksums or install.
  Before, the expected hash came from the same release as the binary, so anyone who could replace
  release assets could replace both. A missing, invalid or unknown-key signature refuses the
  install, and there is no flag to skip the check.
- The signature covers the release version as well as the checksums, and self-update installs
  only a version strictly newer than the one running, with or without `--force`. An older signed
  release cannot be replayed to roll a binary back, and the same version is not reinstalled.
- Links the server supplies (the sign-in and step-up approval URLs) are validated before
  `thothctl` opens them: https only (http only for loopback), no credentials, whitespace, control
  characters or quotes, and a host that is loopback, an `atensecurity.com` or `authkit.app`
  domain, or shares a domain with the configured API host. Otherwise the link is not opened, a
  warning is printed, and the URL, which is already printed, can be opened by hand. The browser
  is now opened without a shell: Windows no longer goes through `cmd /C start`, which could run a
  command from a crafted URL and truncated legitimate links holding `&`.
- The MCP proxy takes the context the enforcer judges a call by (purpose, identity, auth and
  delegation context, model and cost, original request, data classification, action attestation
  id) from the call's own parameters and the operator's configuration, never from the tool
  arguments, which the model chooses. A model could otherwise declare its own purpose, role or
  a lower data classification. Arguments can still raise a call's sensitivity but never lower it.

### Changed

- `thoth update --force` and `thothctl update --force` no longer reinstall the current version or
  an older one: an update installs only a strictly newer release whose signature verifies. The
  flag is still accepted, so existing scripts do not break, prints a note and does nothing.

## 0.3.15 - 2026-11-05

Release of the macOS runtime (`thoth` and `thothctl`) for Apple Silicon and
Intel, and of the Linux runtime for x86_64 and arm64 (`install.sh` installs it).
Windows artifacts are not included and remain at v0.3.6.
This release fixes three ways the MCP proxy could show policy less than the tool call it
forwarded, so anyone running the proxy should update. `settings recipient-policy` needs the
server from production v0.6.32 or later.

### Security

- The proxy now evaluates policy on the arguments that will actually run. It used to build the
  policy input from a rewritten copy in which every string was treated as a URL and a value
  holding something that looked like a secret was replaced whole, so part of a tool call could be
  hidden from policy rules while the original arguments were still forwarded. Only real URLs
  are rewritten now, credentials are masked in place so the rest of the value stays readable, and
  the proxy's local checks read the original arguments, which are never serialized or sent.
- A credential is masked to the end of its token (the next whitespace, quote or shell
  separator, matched without regard to case), so no tail of it reaches the copy sent to Thoth.
  If masking hid path-like text glued to a credential, the call is held for approval instead of
  passing.
- The hold for a masked credential never downgrades a call that policy would block or defer: it
  only raises a call that was otherwise clean. Whether a value could hide more than a credential
  is judged against the characters a credential can contain, so punctuation such as `#`, `:`,
  `!` and brackets is caught, and a value under a sensitive key that holds more than a credential
  now counts.

### Added

- `thothctl settings recipient-policy get|set` configures the outside-recipient guard, the same
  setting as the `thoth_recipient_policy` Terraform resource. `set --mode off|observe|enforce`
  chooses whether sends, shares and invitations addressed outside the workspace are only recorded
  or held for review. `--internal-domains`, `--allowed-external-domains` and
  `--allowed-destinations` take comma-separated lists that replace the stored list, and each has
  a matching `--clear-*` flag to empty it. Only the flags given change, and the command needs an
  admin with a recent second factor. Needs the server from production v0.6.32 or later.
- `thothctl settings compliance get|set|clear` declares the compliance regimes the workspace is
  assessed against, without Terraform. `set --regimes soc2,hipaa --mode observe|enforce` declares
  them for the whole workspace: in `observe` each control's result is recorded and no decision
  changes; in `enforce` a declared control that fails can deny an action or hold it for approval.
  `clear` removes the declaration, and `get` shows the regimes, mode and revision. It uses the
  same safeguards as Terraform: the revision it read (a change made since is refused), the
  catalogue the running enforcer reports, and a request ID that can't apply twice. It needs an
  admin with a recent second factor and a plan with compliance mappings. These are mappings to
  help an audit, not certifications.
- `thothctl kill-switch lift [--confirm]` lifts a workspace-wide kill switch. Without `--confirm`
  it shows the agents and endpoints it would release; with it, it lifts the kill switch and reads
  the result back. It releases only the quarantines the kill switch made, so earlier or deliberate
  quarantines stay. It needs an admin with a recent second factor, and a server with the kill
  switch's lift route.
- `thothctl agents mode set` takes `--after-decline raise|stop|quarantine` and
  `--after-decline-minutes 5..1440` (with `raise`): what a person declining one of the agent's
  held actions does. With `raise`, the default, the agent's next actions of the same kind need
  approval for that long, in every session; `stop` isolates that session; `quarantine`
  quarantines the agent. Leaving them out keeps the current setting. Needs the server from
  production v0.6.29 or later.

### Changed

- Registering an agent (`thothctl init`) needs an admin on every workspace, and
  setting its mode while registering needs a recent second factor when signed in as a person;
  API keys are exempt, as for `agents mode set`. The server enforces this from production
  v0.6.31 or later; `thothctl` shows the server's refusal as it is.

## 0.3.14 - 2026-10-29

Release of the macOS runtime (`thoth` and `thothctl`) for Apple Silicon and
Intel, and of the Linux runtime for x86_64 and arm64, the first Linux release
since v0.3.6 (`install.sh` installs it). Windows artifacts are not included and
remain at v0.3.6.
Evidence pack commands need the server from production v0.6.18 or later
(deployed 29 October 2026); session isolation needs v0.6.14 or later.

### Added

- **Evidence packs.** `thothctl evidence pack build [--period-start RFC3339 --period-end RFC3339]`
  builds a signed evidence pack for a period of up to 31 days (the previous calendar month by
  default), in the background; `thothctl evidence pack list` shows its status; `thothctl evidence
  pack download --pack-id <id> [--output-dir DIR]` saves every part (paid plans, or a trial's
  read-only retention window), fetching each from its short-lived link without sending your Thoth
  credential to storage.
- **Offline verification.** `thothctl evidence verify --pack <part>...` checks every part of a pack
  with no network access: the part sequence and file digests, each manifest's signature, every
  decision's attestation and receipt signature over the exact bytes it covers, the event chain's
  hashes, signatures and continuity, links and counts. A key is trusted only for its published
  purpose, from the list built into `thothctl`, or from `--trusted-key PURPOSE=SHA256` (repeatable)
  instead. The summary says what verification shows and what it does not (that every agent action
  reached Thoth, or that any control or requirement is met). `--json` gives a machine-readable
  result.
- **Published signing keys.** `thothctl evidence trusted-keys [--json]` prints the decision-receipt
  and evidence-pack key fingerprints built into this release, as published at
  https://docs.atensecurity.com/signing-keys.json.
- **Session isolation.** `thothctl investigate isolate --session-id <id> [--quarantine-agent]
  --confirm` makes Thoth deny every action in one session until it is released, while the agent's
  other sessions continue; `--quarantine-agent` also quarantines the agent.
  `thothctl investigate release --session-id <id> --confirm` releases it and restores the session's
  earlier status; an agent quarantine stays until lifted with `thothctl agents quarantine lift`.

## 0.3.13 - 2026-10-28

Release of the macOS runtime (`thoth` and `thothctl`) for Apple Silicon and
Intel. Linux and Windows artifacts are not included and remain at v0.3.6.
Built with Rust 1.99.1. Versions 0.3.13 to 0.3.16 were prepared in the
repository on 25 October but never published; this release contains all of
them. Some commands need the server from production v0.6.13 or later
(deployed 28 October 2026).

### Added

- **Policy rules.** `thothctl governance policies list|create|update|toggle|promote|decide|delete`
  manages policy rules in dev or prod. A rule created by someone who is not an org admin stays
  pending until an org admin approves it with `decide`; `delete` needs `--confirm`.
  `thothctl governance policies simulate --environment dev|prod --tool <name> --agent-id <agent>
  [--params JSON]` shows what Thoth would decide for one tool call, and which rules matched,
  without running it. A simulation changes nothing: no hold, approval request, quarantine,
  notification or record. `--agent-id` is required on self-serve and trial workspaces.
- **Exceptions.** `thothctl exceptions list|get|create|review`: request a policy exception for a
  blocked action (`--violation-id`, `--justification`, `--frequency`, `--data-sensitivity`), and
  review requests (`--decision approve|deny|request_changes|approve_with_modification`, with
  `--policy-change-file` for a modification). `thothctl exceptions artifacts list|get|apply`
  applies an approved exception's policy change as a policy bundle (`--format rego|cedar`,
  `--mode enforce|observe`) and ends its temporary override; the same policy is never applied
  twice, and applying needs a plan with policy bundles.
- **Held actions.** `thothctl approvals get --approval-id <id>` shows one held action, and
  `thothctl approvals resolve --approval-id <id> --decision approve|deny [--note TEXT]` approves or
  denies it. Repeating the same decision is harmless and a conflicting one is refused.
- **Agents and endpoints.** `thothctl agents quarantine set|lift --agent-id <id>` quarantines an
  agent or lifts the quarantine. `thothctl agents discovered list|promote|block|unblock` acts on
  agents Thoth has seen calling without a registration (`block` needs `--confirm`).
  `thothctl kill-switch [--env dev|staging|prod] --confirm` quarantines every registered agent and
  active endpoint and stops running sessions; `thothctl endpoints quarantine set|lift
  --endpoint-id <id>` is the way back. `thothctl fleets
  list|get|create|update|delete|deploy|pause|rollback` manages fleets (`delete` and `rollback` need
  `--confirm`), and `thothctl endpoints set-mode --endpoint-id <id> --mode enforce|observe|off`
  sets one or more endpoints' mode.
- **Tools.** `thothctl tools confirm --agent-id <id>` declares a tool for one agent; without it the
  declaration covers every agent.
- **People and sign-in.** `thothctl team` manages people as a signed-in admin: on self-serve and
  trial workspaces `team members list|remove|set-role`, `team invitations list|create|revoke` and
  `team requests list|approve|deny`; on dedicated workspaces `team org-members
  list|invite|remove|set-role`. Neither removes yourself or the last admin.
  `thothctl settings security get|set|remove` manages sign-in security (`--require-mfa`,
  `--session-timeout-minutes`, `--ip-allowlist`); `get` shows the address Thoth sees you
  connecting from, which an allowlist must include. `thothctl auth step-up` confirms a second
  factor in the browser ahead of time; the proof lasts about 15 minutes and is shared with the
  Terraform provider's `use_thothctl_session`.
- **Slack.** `thothctl slack status|channels|set-channel` and `thothctl slack reviewers
  list|candidates|set` choose the approvals channel and who approves (API keys cannot appoint
  reviewers). `thothctl support status|create|invite|resend` manages the Slack Connect support
  channel with Aten as a signed-in organization admin; writes need `--confirm` and send an
  idempotency key you can reuse with `--idempotency-key` to retry safely.
- **Settings.** `thothctl settings set` changes the shadow-agent policy, the webhook, the SIEM
  destination and PAM. Only the flags given change; secrets are read from files (`-` for stdin),
  never from arguments.
- **Reports and billing.** `thothctl reports generate [--start] [--end] [--wait]` generates a
  report (in the background unless `--wait`), and `thothctl reports compliance-risk [--from] [--to]
  [--scenarios-file]` reads compliance risk, with your own monetary scenarios reported separately
  and never totalled. `thothctl billing statements list|download <YYYY-MM>` gets a paid
  workspace's month-end statements.
- **Model artifacts.** `thothctl model-artifacts list|get|register|verify-provenance|screen|waive|activate`
  takes an artifact through Thoth's activation gate, as the `thoth_model_artifact` Terraform
  resource does. `waive` and `activate` need `--confirm`.

### Changed

- `thothctl reports list` prints a table (report ID, cadence, status, generated, period, denials);
  `--json` keeps the full snapshots.
- `thothctl agents observe-summary` names modified and deferred actions only when there are any.
- Tables print booleans as yes or no, and numbers, instead of `-`.
- `thothctl manual` and `thoth manual` print a reference generated from the commands themselves.

## 0.3.12 - 2026-10-24

Release of the macOS runtime (`thoth` and `thothctl`) for Apple Silicon and
Intel. Linux and Windows artifacts are not included and remain at v0.3.6.

### Added

- `thothctl settings decision-stream get` shows which decisions Thoth sends to your SIEM and how
  delivery is going (last delivered, last failure, failures in the last 24 hours), and
  `thothctl settings decision-stream set --enabled true|false --decisions non_allow|all
  --allow-sample-rate <0-1>` changes it. Turning it on needs a SIEM destination and an admin with a
  recent second factor.
- `thothctl tools confirm` takes `--target-sensitivity public|internal|confidential|restricted` and
  `--acting-privilege standard|elevated|admin`, sent to your SIEM with each decision for the tool.
  Confirming a tool again without them keeps what was declared.
- `thothctl reports download <report-id> [--format pdf|csv] [--output FILE]` saves a completed
  runtime security report. Downloading is on paid plans, and in the read-only window after a trial
  ends.
- `thothctl agents mode get|set --agent-id <id> [--mode observe|enforce] [--high-risk hold|deny]`
  shows or changes an agent's mode, and `thothctl agents observe-summary --agent-id <id> [--days N]`
  shows what enforcing would have denied or held for an agent in observe.

## 0.3.11 - 2026-10-24

Release of the macOS runtime (`thoth` and `thothctl`) for Apple Silicon and
Intel. Linux and Windows artifacts are not included and remain at v0.3.6.

### Added

- `thothctl settings data-handling get` shows what Thoth keeps of tool arguments, prompts and
  tool output for the workspace, and `thothctl settings data-handling set --tool-arguments
  store|hash|redact|drop --prompts store|hash|drop` changes it. Changing it needs an admin with a
  recent second factor, which a signed-in session confirms in the browser. The default is hashed
  arguments and no prompts.
- `thothctl decisions list` lists recorded enforcement decisions newest first, filtered by
  `--outcome`, `--agent-id`, `--tool`, `--reason-code`, `--rule-id`, `--since` and `--until`,
  with `--cursor` for the next page. `thothctl decisions export` downloads the same selection as
  CSV (at most 5,000 decisions; it says when more matched). Export needs an admin and, during a
  trial, a paid plan.

## 0.3.10 - 2026-10-23

Release of the macOS runtime (`thoth` and `thothctl`) for Apple Silicon and
Intel. Linux and Windows artifacts are not included and remain at v0.3.6.

### Fixed

- Commands that need a recent second factor, such as `thothctl api-keys create`, no longer fail
  with HTTP 403 for signed-in sessions. The command prints and opens a confirmation link; you
  confirm in the browser with your authenticator, and it continues. That session can then run
  such commands for 15 minutes without asking again (the proof is kept in
  `~/.thoth/step-up.json`, readable only by you, and works only with that session). Needs a
  GovAPI with browser step-up for the CLI.

## 0.3.9 - 2026-10-23

Release of the macOS runtime (`thoth` and `thothctl`) for Apple Silicon and
Intel. Linux and Windows artifacts are not included and remain at v0.3.6.

### Changed

- Trial and self-serve workspaces use `https://api.atensecurity.com` as their GovAPI by default.
  `https://govapi.trial.atensecurity.com` reaches the same service, and sessions saved for it keep
  working.
- `thothctl mcp config --trial` points clients at `https://mcp.atensecurity.com/<tenant>`, the
  dedicated MCP host. `https://govapi.trial.atensecurity.com/thoth/mcp/<tenant>` keeps working.

### Fixed

- A `thothctl auth login` session no longer stops working after about five minutes. The saved
  session now includes a refresh token, and commands renew the access token through GovAPI shortly
  before it expires. Each renewal re-checks the workspace membership and admin role. Sessions
  saved by 0.3.8 need one new login.

## 0.3.8 - 2026-10-19

Release of the macOS runtime (`thoth` and `thothctl`) for Apple Silicon and
Intel. Linux and Windows artifacts are not included and remain at v0.3.6.

### Added

- `thothctl mcp config` generates client configuration for the tenant's Thoth
  configuration MCP endpoint, including Claude Code and Cursor. OAuth is the
  default; API-key configuration references an environment variable without
  embedding the credential.

- `thothctl tools list` shows tools discovered from your agents with their
  proposed effect classes, and `thothctl tools confirm` records an admin's
  confirmed classes. Only confirmed classes change decisions. `thoth tools`
  forwards to the same commands.
- `thothctl init --agent-id AGENT --profile PROFILE` gives an agent a governance
  profile (`safe-default`, `coding-agent`, `finance-operations` or
  `customer-support`), pinned at `--profile-version` (default `1.0.0`).
- The MCP proxy reports the tools an MCP server lists, including its
  `readOnlyHint`, `destructiveHint` and `openWorldHint` annotations, as
  advisory proposals. Annotations are claims made by the server, never
  authority.

### Fixed

- `thothctl auth login` works for trial and self-serve workspaces with no options: sign in in the
  browser, and GovAPI finds your workspace from the organization you signed in to. The workspace
  is saved to `~/.thoth/current-workspace.json`, so later commands no longer need `--tenant-id`.
  A 32-character workspace ID still works and selects the shared GovAPI host. GovAPI finds the
  WorkOS organization from the workspace instead of the email domain, and the admin check uses
  the workspace role GovAPI reports.

### Privacy

- The proxy removes schema `default`, `example`, `examples`, `const` and `enum`
  values before reporting tools, keeps parameters with those names, and
  percent-encodes the tenant ID. Set `THOTH_TOOL_INVENTORY=off` to disable
  reporting.

### Changed

- Added internal broker execution plumbing that is not enabled in this
  release and changes no runtime behaviour.

## 0.3.7 - 2026-09-12

Stable release of the macOS runtime (`thoth` and `thothctl`) for Apple Silicon
and Intel. This is the global latest release; Linux and Windows artifacts are
not included and remain at v0.3.6. This client release does not change the
platform readiness status.

### Security

- Updated the HTTP/2 stack from `h2` 0.4.13 in v0.3.6 to 0.4.19, fixing
  RUSTSEC-2026-0258 (unbounded queuing of empty DATA frames through `hyper`).
  The advisory is patched in h2 0.4.16 and later.

### Added

- Carried an action attestation ID through every governed tool call. The proxy
  reuses `action_attestation_id` from the request when supplied and otherwise
  generates one, sends it to the enforcer, and reports it on decision responses
  and on both the request and terminal telemetry events, so an attempt can be
  correlated end to end.
- Reported decision evidence on `ALLOW` and `BLOCK` responses, which previously
  carried none. `BLOCK`, `DEFER` and `STEP_UP` responses now include the
  enforcement trace ID, action attestation ID, authorization decision, reason,
  reason code, action classification and risk score when the enforcer supplies
  them.

### Fixed

- Stopped writing enforcer error response bodies and selected response headers
  into proxy logs when a call fails. A failure is now recorded as a reason code
  (`enforcer_transport_error`, `enforcer_http_error`, `enforcer_invalid_response`)
  with the HTTP status only, so response content cannot reach logs.
- Distinguished an enforcer response with no recognized decision from a genuine
  `BLOCK`. Both still fail closed, but the former is now recorded as
  `enforcer_invalid_response` rather than being indistinguishable from a policy
  denial in evidence.
- Preserved request-side correlation IDs on the terminal event when the enforcer
  is unreachable, returns an error status, or returns an undecodable body, so a
  failed call is still traceable to the attempt that caused it.
- Kept a locally escalated `STEP_UP` from exporting a receipt that the
  underlying `ALLOW` never carried.
- Distinguished an absent model risk score from one the enforcer explicitly
  reported as null, and stopped copying non-numeric risk payloads into decision
  evidence.
- Cleared stale request-side reason fields from terminal telemetry so a decision
  reason always describes that decision.

### Known limitations

- On Windows the proxy API key file (`~/.thoth/proxy_api_key.json`) is written
  with inherited ACLs. The owner-only permission handling that `thothctl`
  applies on macOS and Linux has no Windows equivalent yet, so treat that file
  as readable by any account with access to the user profile until it does.

### Changed

- Serialized the decision-evidence integration fixtures. Each spawns a proxy
  subprocess and a mock enforcer, and running them concurrently exhausted the
  proxy's bounded 5s HTTP timeout, so the proxy failed closed and the suite
  reported six failures unrelated to proxy behavior.


## 0.3.7-rc1 - 2026-09-11

Release candidate. Not a production release and not published to the stable
Homebrew or WinGet channels.

### Added

- Carried an action attestation ID through every governed tool call. The proxy
  reuses `action_attestation_id` from the request when supplied and otherwise
  generates one, sends it to the enforcer, and reports it on decision responses
  and on both the request and terminal telemetry events, so an attempt can be
  correlated end to end.
- Reported decision evidence on `ALLOW` and `BLOCK` responses, which previously
  carried none. `BLOCK`, `DEFER` and `STEP_UP` responses now include the
  enforcement trace ID, action attestation ID, authorization decision, reason,
  reason code, action classification and risk score when the enforcer supplies
  them.

### Fixed

- Stopped writing enforcer error response bodies and selected response headers
  into proxy logs when a call fails. A failure is now recorded as a reason code
  (`enforcer_transport_error`, `enforcer_http_error`, `enforcer_invalid_response`)
  with the HTTP status only, so response content cannot reach logs.
- Distinguished an enforcer response with no recognized decision from a genuine
  `BLOCK`. Both still fail closed, but the former is now recorded as
  `enforcer_invalid_response` rather than being indistinguishable from a policy
  denial in evidence.
- Preserved request-side correlation IDs on the terminal event when the enforcer
  is unreachable, returns an error status, or returns an undecodable body, so a
  failed call is still traceable to the attempt that caused it.
- Kept a locally escalated `STEP_UP` from exporting a receipt that the
  underlying `ALLOW` never carried.
- Distinguished an absent model risk score from one the enforcer explicitly
  reported as null, and stopped copying non-numeric risk payloads into decision
  evidence.
- Cleared stale request-side reason fields from terminal telemetry so a decision
  reason always describes that decision.

### Known limitations

- On Windows the proxy API key file (`~/.thoth/proxy_api_key.json`) is written
  with inherited ACLs. The owner-only permission handling that `thothctl`
  applies on macOS and Linux has no Windows equivalent yet, so treat that file
  as readable by any account with access to the user profile until it does.

### Changed

- Serialized the decision-evidence integration fixtures. Each spawns a proxy
  subprocess and a mock enforcer, and running them concurrently exhausted the
  proxy's bounded 5s HTTP timeout, so the proxy failed closed and the suite
  reported six failures unrelated to proxy behavior.

## 0.3.6 - 2026-07-09

### Fixed

- Emitted behavioral telemetry events from the Rust `thoth` proxy for local
  preflight outcomes (`BLOCK`, `DEFER`, `STEP_UP`) and forwarded execution
  outcomes so Claude Desktop/runtime decisions are ingested through
  `/v1/events/batch` and appear in governance feeds.

## 0.3.5 - 2026-06-10

### Added

- Added MCP vendor registry and catalog verification command surfaces in `thothctl`
  to align CLI capability with current control-plane governance APIs.

### Changed

- Updated release automation and public distribution flow for `thoth` and `thothctl`
  so production release tags drive Homebrew package publication from signed assets.

## 0.3.4 - 2026-05-22

### Fixed

- Corrected local preflight scope handling so `thoth` only enforces tool-name scopes,
  while ignoring non-tool permission scopes (for example `endpoint:checkin`) during
  tool matching.
- Added regression coverage for `tool_call:`-prefixed scope entries to prevent false
  denials in Claude Desktop `filesystem-safe` sessions.

## 0.3.3 - 2026-05-10

### Changed

- Promoted the Thoth binary line to `v0.3.3` for proxy/CLI release packaging.
- Updated public documentation references to the current stable binary line.

## 0.3.2 - 2026-05-10

### Added

- `thothctl billing artifacts` command for AIRS monthly report artifact access:
  - list recent monthly artifact rows with downloadable PDF/CSV links
  - fetch a specific month via `--year` + `--month`
  - optional JSON file output via `--output`

### Changed

- Updated `thothctl` manual pages to document AIRS report artifact workflows
  and command examples.

## 0.3.1 - 2026-05-09

### Changed

- Bumped the Thoth binary line to `v0.3.1`.
- Synced public docs/install references for `thoth` and `thothctl` to the current stable line.

## 0.3.0 - 2026-05-05

### Changed

- Promoted the Thoth binary line to `v0.3.0`.
- Aligned release metadata and published-artifact versioning for `thoth` and `thothctl`.
- Updated release process to consume versioned changelog entries for public release notes.
