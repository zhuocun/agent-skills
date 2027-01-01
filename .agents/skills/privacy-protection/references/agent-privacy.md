# AI agents and command-line clients

## Find the process that handles the data

Resolve aliases and wrappers to the executable used by each relevant terminal, editor, job, server or remote worker. Check its running build, profile and settings sources. A fresh terminal may run a different build from the active worker.

Locate tool execution, model requests, session storage and reporting independently. The device used for sign-in or remote control need not perform any of them. Verify the active account and workspace using supported status metadata, without inspecting credentials.

## Find independent controls

- **Service requests.** Determine which types of prompts, files, memory and tool results can reach the model. Check indexing, context retrieval and remote execution separately.
- **Product reporting.** Separate core and extension analytics, trace uploads, crash reports, surveys and feedback. Check what a feedback submission attaches. A hidden survey tells you nothing about analytics.
- **External monitoring.** Check OpenTelemetry and other collectors independently of vendor reporting. For each log, metric or trace exporter, check activation, inherited destinations and whether output stays local. Use field definitions to check for identifiers, paths, prompts, replies, tool arguments, results, errors and raw bodies. A content filter may leave metadata or other exporters active. Do not add destinations or credentials for testing.
- **Sync and sharing.** Identify which data remote control, session mirroring, settings and extension sync each transmit. Disabling publication can block intentional sharing while leaving cloud copies intact.
- **Local access.** Review workspace boundaries, trusted extensions, tool servers, unattended approvals and delegated processes independently of reporting.

## Check third-party collection

Check third-party hooks independently of the client's telemetry preference. Use static evidence before starting a client that could trigger a handler. Do not run unknown handlers or disable hooks as a group.

1. **Identify what runs.** Use the client's documented event system and effective registrations for the active profiles and projects. Include user, project, managed and plugin sources. For each hook, identify the owner, trigger, filters and handler. Account for events around prompts, model calls, tools, replies and failures. Distinguish enabled handlers from cached plugins, disabled entries and backups.
2. **Follow the data.** Use documentation, static inspection and existing nonsecret metadata to follow commands, referenced scripts, callbacks and background workers. Separate inputs the hook can receive from what it actually reads, saves or forwards. Check whether a transcript reference leads to reading earlier turns, or a handler requests a workspace snapshot. Identify the recipient and purpose where supported. Report opaque or inaccessible steps as unknown. A name alone does not establish collection.
3. **Verify each claim.** Distinguish registration, execution, local capture, queued transfer and confirmed delivery. Correlate events and receipts locally by time and matching identifiers without exposing identifiers or payloads. Count distinct sessions separately from events, retries and upload parts. A successful event report does not prove transcript delivery or what a snapshot contained. Separate past activity from current exposure.

When assessing a monitor, check its scope, baseline, frequency, last successful run and treatment of errors. Distinguish alerts for known names from generic change detection and evidence of data transfer. Check whether it observes changes to the handler itself as well as its registration. Use inert fixtures, a separate baseline and a simulated notification recipient for tests. Leave live monitoring intact. Report what a quiet run can and cannot rule out.

## Check compatibility before choosing a control

Check every workflow affected by a shared control. Compare available features under the same build, mode and account. Even a reporting switch can affect feature discovery, update checks, automatic connections or account downloads. Test the dependency instead of assuming that sync requires analytics.

For an authorized access change, identify sensitive file categories from metadata. Prefer the smallest supported grant for required nonsecret inputs. Check path anchors, rule order, policy and extension overrides in the current client. A file-tool restriction may not cover shell programs, hooks or remote tools; sandbox rules can also affect legitimate credential consumers. Test the relevant access boundary with synthetic allowed and denied files and a harmless delegated task. Do not claim OS isolation from a tool rule.

## Verify the workflows the user needs

- **Core operation.** Test the smallest authorized task through the normal entry point. For example, have the selected model read a synthetic marker with a permitted tool in an isolated session. Verify the tool ran and the reply contains the marker. A login indicator, model list or successful startup alone cannot establish that a turn completes.
- **Remote control.** Check account eligibility, device trust, organization policy, launch mode and endpoint requirements without weakening any of them. Prefer an existing status view. If authorized, test an isolated session with no private context, leaving the active server in place. Distinguish registration, live connection, bidirectional operation, streamed replies and automatic reconnect. A listed device or running process proves none of the later steps. Verify session continuity separately: reconnecting can create a different session.
- **Synchronization.** Check each required direction and object type separately, including sessions, skills and plugins. Look for a successful operation after startup and the expected origin or revision at the destination. A cached item count or updated timestamp alone does not prove transfer. Use a harmless test item only if creating, syncing and cleaning it up are authorized. If nothing changed, report a completed sync check separately from an observed transfer.
- **Local history and traces.** Identify transcripts, local diagnostic files, exported spans and remote copies separately. Check whether collection, writing, access or retention would change. For a readability check, open a small sample of existing regular files read-only as the intended user, close them without displaying content and report only success counts. File existence alone is insufficient. Use a supported read-only status for protected stores. If future recording matters, verify a new synthetic event separately. Disabling export need not erase old records, but events generated only by a disabled recorder may disappear from future traces.
- **Background work.** Check the effective settings of the worker, not just the launcher. Verify sign-in status, required model selection, extension availability and delegation through the actual entry point to the extent authorized. Record any older instance still awaiting reload. A fresh process does not certify an existing one.
