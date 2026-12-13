# Changelog

All notable changes to `thoth` and `thothctl` are documented in this file.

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
