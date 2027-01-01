# Apply and verify privacy controls

## Establish a safe baseline

Record the saved choice or absence, effective value and controlling source. For each required function at risk, record a repeatable check and its result. Establish how to restore the baseline. Do not risk the only remote connection without an independent recovery path.

Prefer an existing read-only status view. Before launching anything, check for startup hooks, sync, model requests, profile writes and new remote sessions. Require authorization for any resulting traffic, disclosure, integration use or cost.

Test uncertain configuration support only in a disposable profile without real credentials, private workspaces, live hooks or outbound destinations. Compare two valid values or use a deliberately invalid value for the same field as a negative control. If both pass silently and the resolved setting never changes, support is unproven. Compare errors with the untouched baseline.

If a required feature could break, test the proposed change in a comparable session before saving it. Isolate that session from active work and live profile writes. A parser check cannot establish live compatibility. If no safe test is possible, defer the change and explain why.

## Change only what was authorized

Prefer a supported settings interface. Confirm the account, scope and current value immediately before writing. Set the desired state rather than toggling blindly. If a write times out or its result is ambiguous, read back the setting before retrying. If the outcome remains unknown, stop dependent changes.

For a supported file edit:

1. Confirm the real target, ownership, links, access controls and whether another process owns the file in memory. If safe editing cannot be established, use the product interface or defer. Record an exact protected backup outside shared, synced or tracked locations, or record that the file did not exist. Never include a backup in the report.
2. Merge only the approved fields using the actual file format. Preserve unrelated values, comments, lists, ordering where meaningful and access protections. Validate the candidate and compare parsed values privately. Check that the changed paths are exactly the intended ones; avoid exposing neighboring secrets in patch context.
3. Use a protected temporary file on the same filesystem and a platform-supported atomic replacement that preserves required metadata. Guard against concurrent writes using the product's lock or conditional update where available. Recheck the original content and target immediately before replacement. If either changed, reread and recompute. If there is a live competing writer and no coordination mechanism, defer.
4. Reopen the saved file and independently verify the intended difference, unrelated settings and access protections. Remove temporary working copies. Retain only the protected rollback material required by the user.

## Verify at the relevant level

- **Stored:** reopen the control or reread the saved fields. Parsing checks syntax; schema validation checks recognized values only to the extent the schema enforces them. A successful exit can mask an ignored option.
- **Effective:** inspect the resolved setting and its source in the actual profile, launcher and policy context. Check a fresh process for startup-only settings when launching one is safe. A parent environment, stripped child environment or file timestamp does not establish the running client's state.
- **Behavior:** repeat the baseline checks with the smallest harmless input that distinguishes success from failure. Check both the intended reduction and required functions. Use synthetic fixtures for permission tests. For export, use only authorized, content-free evidence from the relevant emitter or recipient. Account for batching, sampling and delayed delivery; silence alone is inconclusive.
- **Account:** read back the choice at the same scope through the authenticated interface. Check its effective reach separately. Do not create a public item, share a real record or broaden access to test visibility.

## Recover safely

If a required function regresses or unrelated state changes, stop dependent edits. Reverse only your own change when safe. Restore the exact backup only if the target still matches your write and no live writer can overwrite it. Otherwise preserve intervening changes and revert the affected fields through the supported interface, or report the conflict. Restore inheritance when the prior value was absent. Repeat the affected checks after rollback. A local rollback cannot undo an upload or restore a terminated session.
