# Changelog

All notable changes to `thoth` and `thothctl` are documented in this file.

## Unreleased

### Added

- `thothctl settings changes list`, `show`, `approve` and `reject`: settings changes an API key asked for that wait
  for a signed-in admin because they loosen security (today: data handling, the outside-recipient guard, the compliance declaration, fleets, the MCP vendor registry, the SIEM decision stream, model artifacts, agent registration, device governance, the SIEM destination, the alert webhook, tool risk overrides, MCP control, the secret broker and the model router). `show` lists the setting now, what the
  change would set and each field it loosens; `approve` shows the same, needs `--yes` or a typed confirmation, and
  runs the same fresh second factor or sign-in as other approvals. An API key is refused before anything is sent.
  Needs the platform release that holds a key's loosening data handling change.

### Changed

- `thothctl browser providers upsert` and `browser policies upsert` with an API key: when the change turns a
  provider or policy off, moves a policy toward monitor or changes its provider or rules, they say that nothing
  changed, name the pending change and how an admin approves it.
- `thothctl settings data-handling set` with an API key: when the change loosens anything, it now says that nothing
  changed, names the pending change and how an admin approves it, instead of printing the answer as an update.
- `thothctl settings recipient-policy set` with an API key: the same, for a change that loosens the outside-recipient
  guard. `thothctl settings changes show` lists the fields of any held setting, not only data handling.
- `thothctl settings compliance set` and `clear` with an API key: the same, for a change that removes a declared
  regime, clears the declaration or moves it from enforce to observe.
- `thothctl settings set --tool-risk-override` with an API key: when the change lowers a tool's risk tier, removes an
  override that raised it, or sets a value Thoth does not know, it says that nothing changed, names the pending change
  and how an admin approves it. The same for a change that loosens MCP control (off, observe, pass-through, or a new
  approved host). Raising a tool's tier applies at once.
- `thothctl settings secret-broker set` with an API key: a change that loosens the secret broker (a new or wider
  allowed host, any change to the bindings, strict endpoint mode or failing on a missing secret turned off, turning it
  on or off) says that nothing changed and names the pending change, instead of "Saved".
- `thothctl settings set` with an API key: when the change turns off or moves the SIEM destination or the alert
  webhook, changes the SIEM provider or clears a signing secret, it says that nothing changed, names the pending
  change and how an admin approves it. A new `--siem-secret-file` or `--webhook-secret-file` sent with such a change is
  refused; send the secret on its own.
- `thothctl fleets update`, `delete`, `pause` and `rollback` with an API key: when the change loosens the fleet, they
  say that nothing changed, name the pending change and how an admin approves it. `thothctl settings changes show`
  reads a held fleet change as the fleet it would leave, with the fleet and the action.
- `thothctl settings decision-stream set` with an API key: the same, for a change that sends the SIEM less.
- `thothctl model-artifacts register`, `screen`, `verify-provenance` and `activate` with an API key: when the step
  loosens the artifact's checks, they say that nothing changed, name the pending change and how an admin approves it.
  `thothctl settings changes show` reads a held model artifact change as the artifact it would leave, with the
  artifact and the step. `thothctl model-artifacts waive` with an API key is refused: a waiver is a person's decision.

## 0.4.6 - 2026-12-12

Requires platform: v0.6.53

This release changes which credential the Claude Code hook sends, lets an agent in observe keep working while Thoth
cannot be reached, and makes the hook's self-protection read shell commands instead of refusing every mention of a
protected path. One change needs action before you upgrade: the hook now always sends the agent's key, so a machine
where developers sign in instead needs the hook installed with `--credential session` (Fixed). Working sessions for
`thothctl auth login` on a customer-hosted deployment need platform v0.6.54 or later, as do `thothctl slack link` and
`thothctl slack links`. A trust bundle that carries a decision receipt key needs this release on every machine first.

### Added

- `thothctl slack link <code>`, `thothctl slack links list` and `thothctl slack links unlink`: on a customer-hosted
  deployment whose own Slack app is connected, link your Slack account with the code `/thoth link` shows you in
  Slack. Linking needs a fresh sign-in and a verified email that matches your Slack account; a link lasts 30 days. You
  can list and remove your own link; an org admin can list and remove anyone's. A link alone grants nothing: deciding
  a held action from Slack still needs you on the approver list.

- On a customer-hosted deployment, `thothctl auth login` now keeps working for a whole working session, 6 hours from
  the sign-in by default, instead of about five minutes. `thothctl` renews it silently, prints when it ends, and when
  it ends, or is ended, says why and asks you to run `thothctl auth login`. Sensitive actions (keys, security settings,
  policies, approvals) still ask you to sign in again first. Needs a platform release with working sessions and a
  deployment that requires a fresh sign-in for those actions; otherwise sign-in behaves as before.
- `thothctl auth logout` ends the saved sign-in: on a customer-hosted deployment it also ends the working session on
  the server, so a copy of the saved file can no longer be renewed, and it deletes the file.

- `thoth hook trust-bundle verify-live <FILE>` checks a trust bundle from Aten before you distribute it to machines.
  It verifies the bundle's signature and validity, prints its tenant, apex domain, key, validity and pins, then
  connects to your deployment's enforcer (`enforce.<tenant>.<apex domain>`, or `--host`, with `--port` for a port
  forward) without sending a request or a credential, and prints the key of the certificate it serves beside the
  bundle's pins. It exits 0 only when the signature, the validity window, the certificate and a pin all pass;
  otherwise it says not to distribute the bundle.
- The enterprise kit's `configure-claude-code.sh` prints the trust bundle's pins when it installs the bundle, so the
  MDM log can be compared with that check. Installing still needs no network.
- `thothctl auth login` prints `email:` beside `subject:`: the signed-in person's email when the sign-in token
  carries it marked verified (`email` with `email_verified` as the boolean `true`), or "not in token" otherwise, so you
  can see whether approvals will be able to check you against whoever raised a held action. `--json` adds
  `user_email`. It is read from the token for display only.
- `thoth hook doctor` starts its report with what will stop the machine on a known date: a warning when the trust
  bundle pins one enforcer key and lists no next key (a key rotation would block every tool call until a new bundle
  arrives), and the expiry date of the trust bundle, this machine's key and the fleet enrolment key (read from the
  `enrolment-key-expires-at` file the enterprise kit installs), with a warning when they all fall within 7 days of
  each other. Warnings only; the exit code is unchanged.

### Changed

- `thothctl agents mode set --help` now says what an approved scope does: it lets the agent's calls pass Thoth's
  identity check in enforce, and does not let a tool run without a hold. To let specific tools run without a hold, an
  org admin approves a policy rule that grants them (`thothctl governance policies`). Nothing else changes.
- The Claude Code hook still fails closed, with one exception: it no longer blocks an agent in observe mode only
  because Thoth cannot be reached. Observe only records what enforcing would decide, so an agent that a recent
  decision signed by Thoth confirmed is in observe can keep working for a short time while Thoth is unreachable. A
  stale or unsigned decision is never reused. The hook prints a line saying so and records the call on the machine;
  these calls are not sent to Thoth and do not appear in your workspace's activity. Enforce, containment (kill switch,
  quarantined agent or endpoint, isolated session), a refused key and any other answer from Thoth still block. On a
  dedicated or customer-hosted deployment this works only when your trust bundle carries that deployment's decision
  receipt key (below); without one, an unreachable enforcer still blocks every call.
- A trust bundle can now carry your deployment's decision receipt public key, signed by Aten with the rest of the
  bundle, so the hook on a dedicated or customer-hosted deployment can check observe-mode decisions while that
  deployment cannot be reached. Send the public key with your certificate pin when you ask for a bundle.
  `thoth hook trust-bundle verify` prints its fingerprint and `thoth hook doctor` reports it. Existing bundles stay
  valid. A bundle that carries the key needs this release or later: an older hook refuses it and blocks every call.

### Fixed

- `thothctl approvals list` and `approvals get` no longer print `0001-01-01` for a time that was never recorded:
  `Requested` falls back to when the hold was raised, and `Decided` is left out until someone decides. A pending
  held action past its `Expires` time is shown as `expired`, because it can no longer be approved and its action did
  not run. `approvals list --status expired` lists them, and with a Thoth service that has this change
  `--status pending` leaves them out. `approvals list --help` and `approvals get --help` now say how long a held
  action waits (15 minutes, or 5 when Thoth's risk model also called for review) and that an approved call retried
  in the same session runs once.

- The Claude Code hook now sends its agent's key and never a saved sign-in. It used to prefer a session saved by
  `thoth auth login` or `thothctl auth login` (`~/.thoth/sessions/...`) over a configured key, so on a machine where an
  admin or approver had signed in, every hook decision was made as that person, and they could not approve the holds
  the hook raised. The key comes from `THOTH_API_KEY`, `THOTH_API_KEY_FILE` or `~/.thoth/proxy_api_key.json`; without
  one the hook blocks the call and says so, even when a sign-in is saved. The person shown as raising an action is
  still `THOTH_USER_ID`.
- **Action needed if your developers sign in instead of using an agent key:** install the hook with
  `thoth hook install claude-code --credential session` (the enterprise kit's configure scripts write it for the
  `user-login` path). The hook then sends the signed-in person's session and never a key. The flag is read from the
  hook's arguments only, never from the environment.
- `thoth hook doctor` prints which credential the next call will use (an agent key by its prefix and key id, or a
  sign-in by its subject; never the secret), warns when a credential of the other kind is on the machine and ignored,
  and warns when the hook would have none.
- `--org-api-key-file` and `api-keys authorize --api-key-file` now accept the file that
  `thothctl api-keys create --json > key.json` saves, as well as a file holding only the key, the same two forms the
  hook's key file takes. They used to send the whole JSON as the key and fail with "failed to parse header value". A
  file that is empty, is JSON without an `api_key` string, or holds more than one key is refused with a message that
  names the file and the reason, never its contents.
- `thothctl api-keys list` now shows who created each key (`created_by`), which the platform has returned since
  v0.6.51 but the readable list left out: a user ID or `api-key:<key ID>`, "a Thoth service", or "not recorded".
  `--json` was already complete.
- `thothctl browser sync` no longer applies a browser policy in `monitor`. It used to write a monitor policy exactly
  like an enforce one, so the browser blocked extensions. Now it prints `would block:` with the extensions the policy
  would block and writes no managed policy file, and on macOS, Windows Chrome, Safari or with `--output-root` it
  renders no MDM export, because browser managed policy has no report-only form. Only `enforce` writes the policy.
- When a policy moves from `enforce` to `monitor`, `browser sync` removes the policy files it wrote while enforcing.
  It removes only a file it recorded writing (by path and SHA-256, in `/var/lib/thoth/browser-sync-state.json` on
  Linux, `/Library/Application Support/Thoth/` on macOS, `%PROGRAMDATA%\Thoth\` on Windows, or beside
  `--output-root`) and that is unchanged since; another administrator's policy file, or one edited since, stays and is
  reported. A file written by an earlier `thothctl`, which kept no record, is reported for you to remove by hand.
- When a browser policy is turned off or deleted, `browser sync` now removes the policy files it wrote for that
  provider, by the same rule, where it used to leave them for the browser to keep applying. `--dry-run` shows what it
  would remove.
- `browser sync` no longer trusts its state file blindly. It removes a recorded file only when it is one of the
  provider's own policy paths, never follows or removes a symbolic link, and on Linux and macOS refuses to run when
  the state file is not a regular file owned by root (or by you, under `--output-root`) or is writable by group or
  others. It writes the state file with mode 0644 (0600 under `--output-root`). It removes a file only when every
  directory above it is a real directory owned by root (or by you, under `--output-root`) that no one else can write
  (world-writable only with the sticky bit); otherwise it leaves the file and says why. On Windows it removes nothing
  and lists each file for you to remove by hand.
- The Claude Code hook's self-protection no longer refuses a shell command only because it names a protected path.
  It now reads the command: one that only mentions a protected path, such as in a message or a log line, runs, and one
  that reads, changes or runs a protected file is still refused.
- Every self-protection refusal now names what it matched and the rule, where it used to print one generic sentence.
- A `thothctl` command given a file in `.thoth`, such as a saved sign-in under `~/.thoth/sessions`, is still refused,
  and the refusal now says why: an agent may not use a person's admin session. It suggests running the command
  yourself or using an API key meant for automation (`--org-api-key-file`).


## 0.4.5 - 2026-12-11

Requires platform: v0.6.53

This release lets a machine on a dedicated or customer-hosted deployment add itself to your endpoint inventory, runs
the MCP proxy on trial and self-serve workspaces, and makes `thothctl` sign-in and key creation work on a
customer-hosted deployment. Two changes need action before you upgrade: approving a policy rule with `thothctl` now
needs `--revision`, and `thoth run` with a custom apex domain needs your trust bundle. Read Changed first. Enrolment
and approving a rule by revision need platform v0.6.53 or later.

### Changed

- `thothctl governance policies decide --decision approve` now needs `--revision <N>`, the `rule_revision` that
  `thothctl governance policies list` prints for the rule you reviewed. If the rule changed since, nothing is decided.
  Workspaces on platform v0.6.53 refuse an approval without a revision, so update `thothctl` and add `--revision` to
  any script that approves rules. Rejecting needs no revision.
- `thoth run` with an `--apex-domain` other than the default now needs the Aten-signed trust bundle for your tenant
  (`--trust-bundle <FILE>`, or the location the hook uses) and refuses to start without one. Install the bundle from
  your deployment kit before you upgrade. The default apex and `--runtime shared` are unchanged.
- `thoth run --runtime shared` now refuses `--trust-bundle`, as the hook does, where it ignored it without a word. A
  trust bundle is for a dedicated or customer-hosted deployment; remove the option when you use the shared runtime.
- The enterprise kit's Jamf extension attribute adds an `enrol=` field to its status line. If you parse the line,
  expect the new field.
- With platform v0.6.53, an endpoint that `thoth` registers with a runtime key starts in `enforce`, also with
  `THOTH_ENV=dev`; a signed-in admin sets shadow or off. With an organisation key,
  `thothctl agents mode set --after-decline` can only make the setting stricter.

### Added

- Fleet enrolment, on a dedicated or customer-hosted deployment. `thothctl api-keys create --fleet-id <fleet id>
  --permission enroll` creates a key that can only add machines in that fleet to your endpoint inventory.
  `thoth hook enrol` uses it, with the agent key the hook already has, to list this machine; running it again is safe.
  The Claude Code hook also enrols the machine in the background on first use when the enrolment key is installed, and
  enrolment never delays or changes a decision. `thoth hook doctor` and `thoth health` show whether the machine is
  enrolled. The enterprise kit can deliver the enrolment key to each Mac with Jamf.
- The MCP proxy works with trial and self-serve workspaces: `thoth wrap-config --runtime shared` or
  `thoth run --runtime shared`. Register each agent in the workspace first. On the shared runtime the proxy does not
  register the machine as an endpoint, so quarantining one device does not apply; agent quarantine and the kill switch
  do.
- `--redirect-uri` on every `thothctl` command that connects to your deployment.

### Fixed

- `thothctl auth login`, and commands that ask you to sign in again such as `thothctl api-keys create`, work on a
  customer-hosted deployment without `--redirect-uri`.
- When `thothctl api-keys create` fails and the answer is lost, the error says a key may have been created and how to
  find and revoke it with `thothctl api-keys list` and `thothctl api-keys revoke` before you run it again.
- `thoth hook doctor` reads the key's expiry date from `THOTH_API_KEY_EXPIRES_AT`, as `thoth health` does, and both
  say when that value is set but cannot be read.
- `thothctl` no longer warns about a sign-in link on your identity provider's host; it asks you to check the address
  and open the link.
- When the platform returns a new key without its value, `thothctl api-keys create` says to revoke that key before you
  create another.

## 0.4.4 - 2026-12-10

This release is about the day a machine's API key stops working. Some output, some exit codes and two
recorded reason codes change: read Changed before you upgrade a fleet or a script.

### Fixed

- The Claude Code hook now says when its key was not accepted (it may have expired or been revoked),
  where it gave a generic error. The call is still blocked.
- `thoth health` reports a key as expired from the moment its expiry time passes.
- `thothctl proposals` printed the wrong hint with some errors.

### Added

- A warning before a key expires, from the hook, `thoth hook doctor`, `thoth health` and
  `thothctl api-keys list`.
- A key file may carry the key's expiry date beside the key (`expires_at`). The date is optional.
- The enterprise kit delivers the key's expiry date and reports it: `thoth-verify.sh`,
  `Thoth-Verify.ps1` and the Jamf extension attribute report a `key=` field with three new statuses,
  `key-expiring` (exit code 16), `key-expired` (17) and `key-rejected` (18).

### Changed

- `thothctl api-keys list` without `--json` prints one readable block for each key. A script that
  reads this command's output must pass `--json`.
- `thoth hook doctor` exits 1 when the key's recorded expiry date has passed or the hook saw the key
  refused.
- The enterprise kit's verify scripts exit 16, 17 or 18 for a key that expires soon, has expired or
  was refused, where they exited 0. Decide how your device management tool should show these.
- A decision that could not be fetched because the credential was refused is recorded with the
  reason `enforcer_credential_rejected` or `enforcer_credential_not_authorized`, where it was
  `enforcer_http_error`. An alert or search that matches the old reason must also match the new ones.

## 0.4.3 - 2026-12-09

Requires platform: v0.6.50

This release adds `thothctl` commands for proposals, the organisation enforcement floor and an agent's
effective mode, shows a held call in full before you approve it, and hardens the Claude Code hook. The
new commands need platform v0.6.50 or later.

### Added

- `thothctl org floor get`, `org floor set --mode enforce` and `org floor remove` read and change the
  organisation enforcement floor. An API key can run `set`; `remove` needs a signed-in org admin with
  a recent second factor.
- `thothctl agents effective <agent>` prints the mode an agent really runs in and what decided it.
  `agents list` and `agents get` show the stored mode beside the effective mode.
- `thothctl proposals list`, `show`, `accept`, `decline` and `snooze` read and decide Thoth's
  tool-class recommendations. Accept, decline and snooze are a signed-in admin's steps and need a
  recent second factor.
- `thothctl api-keys create --permission key_issuer`. A key with `write` can no longer create or
  rotate keys unless it also holds `key_issuer`, and only a signed-in organization admin can create
  a key that holds it.

### Security

- The Claude Code hook's local scan can no longer be switched off from the environment. It is set
  when the hook is installed.
- The hook refuses more of the commands that read a credential or the environment, and
  `thoth hook doctor` warns when a credential is exposed to the model's shell.
- The hook labels a call that writes to a place that runs code later, so Thoth can hold it for a
  person in enforce mode. The label is best effort and is not containment.

### Changed

- `thothctl approvals get --approval-id <id>` now prints what the held call would do; `--full`
  prints the whole call, masked.
- `thothctl approvals resolve --decision approve` reads a held call before it approves it. A script
  that approves held calls without a terminal must now pass `--reviewed-digest` for a call whose
  preview was shortened.
- Claude Code hook agents now show their call count, sessions and last seen in the agent list.

## 0.4.2 - 2026-12-05

### Added

- `thoth hook install claude-code --runtime shared` for a workspace on Thoth's shared trial or
  self-serve runtime. The agent must be registered in the workspace before its first call.
- When the shared runtime refuses a call, the hook still blocks it and says why in plain words.
- `thoth hook doctor` prints the runtime and checks the host the hook will use.

### Changed

- `thoth hook install claude-code` now checks that the Thoth host can be reached from this machine
  before it writes the hook.
- `thoth hook doctor` exits non-zero when the host cannot be reached.

## 0.4.1 - 2026-12-02

Update before you use either change against a current Thoth platform.

### Added

- `thothctl agents baseline status`, `report`, `start`, `freeze`, `accept`, `decline`, `settings` and
  `stop` run the behavioural baseline for one agent from a terminal. Accepting and declining need a
  signed-in organization admin with recent MFA.

### Changed

- `thothctl evidence pack download` reads each part from your Thoth API with your own credential. An
  older `thothctl` cannot download packs from a current platform, so update (`thothctl update`) first.

## 0.4.0 - 2026-11-28

This release adds the Claude Code hook, the customer-hosted MCP gateway mode and `thothctl` commands for
held policy bundle changes, and changes several behaviours (search this section for "Upgrade note").

### Security

- Security fixes in the MCP proxy's argument handling and in tenant ID validation. Upgrade.
- **Upgrade note:** the proxy's environment handling for stdio upstream servers changed. An upstream
  that relied on receiving a Thoth variable no longer does.

### Added

- `thoth hook claude-code` checks Claude Code's built-in tools and its MCP tools with Thoth before
  they run. `thoth hook install claude-code` adds the hook, and `thoth hook doctor` checks it. The
  hook also refuses reads of common secret stores; this is a guard against common mistakes, not a
  sandbox or a data-loss-prevention control.
- `thoth hook install claude-code --wait-seconds N` lets the hook wait for a reviewer to resolve a
  held action instead of denying it.
- `thoth gateway` is the customer-hosted MCP gateway. `thothctl api-keys create --kind mcp-gateway`
  issues its runtime key.
- Customer-hosted stacks: `--apex-domain` and `--trust-bundle`, `thoth hook trust-bundle verify` and
  `thoth hook verify-endpoint`. A custom apex needs a trust bundle Aten signs for your tenant.
- New `thothctl` commands: `governance bundle-changes`, `governance policies replay`,
  `tools recommend`, `settings secret-broker`, `settings recipient-policy activity`,
  `approvals approvers`, `--argument-condition` on policy rules, and
  `settings data-handling set --locked true`.
- `thoth run` can withhold values before they leave the machine (`--data-handling-tool-arguments`,
  `--data-handling-prompts`), with a local scan that sends counts and categories only. Local scan
  adds the `mrn` and `dob` categories; they are pattern detectors, not a compliance control.

### Changed

- **Upgrade note:** scripts that parse the old default output of `thothctl tools list` must add
  `--json`. The `--json` output of `thothctl approvals list`, `get` and `resolve` also changes.
- **Upgrade note:** when any secret-broker setting is on, a missing secret or a failed lookup now
  refuses the call.
- **Upgrade note:** the MCP gateway refuses a leased secret outside the accepted length. Check a
  secret before you bind it.
- A decision request too large to evaluate is blocked with the reason `enforcer_request_too_large`.
- The proxy redacts resolved secret values in its logs, telemetry events and error responses.

### Fixed

- `thothctl bootstrap` no longer overrides the proxy's fail-closed default for a missing secret.

## 0.3.16 - 2026-11-07

macOS and Linux release. Windows artifacts are not included and remain at v0.3.6. Update to this
release first: from 0.3.16 on, every update is verified.

### Security

- `thoth update` and `thothctl update` now verify a signature before they install, and install only
  a version newer than the one running.
- Security fix in how `thothctl` opens sign-in and approval links. Upgrade.
- Security fix in how the MCP proxy builds the context a call is judged by. Upgrade.

### Changed

- `thoth update --force` and `thothctl update --force` no longer reinstall the current version or an
  older one. The flag is still accepted and does nothing.

## 0.3.15 - 2026-11-05

macOS and Linux release.

### Security

- Security fixes in the MCP proxy's argument handling. Upgrade.

### Added

- `thothctl settings recipient-policy get|set` configures the outside-recipient guard. Needs
  platform v0.6.32 or later.
- `thothctl settings compliance get|set|clear` declares the compliance regimes the workspace is
  assessed against. These are mappings to help an audit, not certifications.
- `thothctl kill-switch lift [--confirm]` lifts a workspace-wide kill switch.
- `thothctl agents mode set` takes `--after-decline raise|stop|quarantine`: what a person declining
  one of the agent's held actions does. Needs platform v0.6.29 or later.

### Changed

- Registering an agent (`thothctl init`) needs an admin on every workspace, from platform v0.6.31.

## 0.3.14 - 2026-10-29

macOS and Linux release. Evidence pack commands need platform v0.6.18 or later; session isolation
needs v0.6.14 or later.

### Added

- **Evidence packs.** `thothctl evidence pack build`, `list` and `download` build a signed evidence
  pack for a period and save its parts.
- **Offline verification.** `thothctl evidence verify --pack <part>...` checks every part of a pack
  with no network access.
- **Published signing keys.** `thothctl evidence trusted-keys` prints the key fingerprints built
  into this release, as published at https://docs.atensecurity.com/signing-keys.json.
- **Session isolation.** `thothctl investigate isolate --session-id <id> --confirm` makes Thoth deny
  every action in one session until `thothctl investigate release` releases it.

## 0.3.13 - 2026-10-28

macOS release. Some commands need platform v0.6.13 or later.

### Added

- **Policy rules and exceptions.** `thothctl governance policies` manages and simulates policy rules
  in dev or prod, and `thothctl exceptions` requests, reviews and applies policy exceptions.
- **Held actions.** `thothctl approvals get` and `approvals resolve` show and decide a held action.
- **Agents and endpoints.** `thothctl agents quarantine`, `agents discovered`, `kill-switch`,
  `endpoints quarantine`, `endpoints set-mode` and `fleets`.
- **People, sign-in and Slack.** `thothctl team`, `settings security`, `auth step-up`, `slack` and
  `support`.
- **Settings, reports and billing.** `thothctl settings set`, `reports generate`,
  `reports compliance-risk` and `billing statements`.
- **Tools and model artifacts.** `thothctl tools confirm --agent-id <id>` and
  `thothctl model-artifacts`.

### Changed

- `thothctl reports list` prints a table; `--json` keeps the full snapshots.
- `thothctl manual` and `thoth manual` print a reference generated from the commands themselves.

## 0.3.12 - 2026-10-24

macOS release.

### Added

- `thothctl settings decision-stream get|set` shows and changes which decisions Thoth sends to your
  SIEM.
- `thothctl tools confirm` takes `--target-sensitivity` and `--acting-privilege`, sent to your SIEM
  with each decision for the tool.
- `thothctl reports download <report-id>` saves a completed runtime security report.
- `thothctl agents mode get|set` shows or changes an agent's mode, and
  `thothctl agents observe-summary` shows what enforcing would have denied or held.

## 0.3.11 - 2026-10-24

macOS release.

### Added

- `thothctl settings data-handling get|set` shows and changes what Thoth keeps of tool arguments,
  prompts and tool output. The default is hashed arguments and no prompts.
- `thothctl decisions list` lists recorded enforcement decisions, and `thothctl decisions export`
  downloads the same selection as CSV.

## 0.3.10 - 2026-10-23

macOS release.

### Fixed

- Commands that need a recent second factor, such as `thothctl api-keys create`, no longer fail for
  signed-in sessions. The command opens a confirmation link and continues once you confirm in the
  browser.

## 0.3.9 - 2026-10-23

macOS release.

### Changed

- Trial and self-serve workspaces use `https://api.atensecurity.com` by default. Sessions saved for
  the earlier host keep working.
- `thothctl mcp config --trial` points clients at `https://mcp.atensecurity.com/<tenant>`. The
  earlier address keeps working.

### Fixed

- A `thothctl auth login` session no longer stops working after a few minutes. Sessions saved by
  0.3.8 need one new login.

## 0.3.8 - 2026-10-19

macOS release.

### Added

- `thothctl mcp config` generates client configuration for the tenant's Thoth configuration MCP
  endpoint, including Claude Code and Cursor.
- `thothctl tools list` shows tools discovered from your agents with their proposed effect classes,
  and `thothctl tools confirm` records an admin's confirmed classes. Only confirmed classes change
  decisions.
- `thothctl init --agent-id AGENT --profile PROFILE` gives an agent a governance profile
  (`safe-default`, `coding-agent`, `finance-operations` or `customer-support`).
- The MCP proxy reports the tools an MCP server lists as advisory proposals.

### Fixed

- `thothctl auth login` works for trial and self-serve workspaces with no options, and later
  commands no longer need `--tenant-id`.

### Privacy

- The proxy removes schema default and example values before reporting tools. Set
  `THOTH_TOOL_INVENTORY=off` to disable reporting.

## 0.3.7 - 2026-09-12

macOS release.

### Security

- Updated the HTTP/2 stack, fixing RUSTSEC-2026-0258.

### Added

- An action attestation ID is carried through every governed tool call, so an attempt can be
  correlated end to end.
- `ALLOW` and `BLOCK` responses now report decision evidence.

### Fixed

- Thoth error response content is no longer written to proxy logs when a call fails; a failure is
  recorded as a reason code.
- A response with no recognized decision is recorded as `enforcer_invalid_response`. It still fails
  closed.
- A failed call keeps its correlation IDs, so it is traceable to the attempt that caused it.

## 0.3.7-rc1 - 2026-09-11

Release candidate for 0.3.7. Not a production release.

## 0.3.6 - 2026-07-09

### Fixed

- Decisions the proxy makes locally (`BLOCK`, `DEFER`, `STEP_UP`) and forwarded execution outcomes
  now appear in governance feeds.

## 0.3.5 - 2026-06-10

### Added

- MCP vendor registry and catalog verification commands in `thothctl`.

### Changed

- Homebrew packages are published from signed release assets.

## 0.3.4 - 2026-05-22

### Fixed

- Fixed false denials caused by non-tool permission scopes being matched against tool names.

## 0.3.3 - 2026-05-10

Maintenance release.

## 0.3.2 - 2026-05-10

### Added

- `thothctl billing artifacts` lists monthly report artifacts with PDF and CSV links, or fetches a
  specific month with `--year` and `--month`.

## 0.3.1 - 2026-05-09

Maintenance release.

## 0.3.0 - 2026-05-05

Maintenance release.
