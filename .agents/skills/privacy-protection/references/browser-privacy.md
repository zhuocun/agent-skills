# Browser, assistant and search privacy

## Establish the effective profile

Use the browser's profile and policy views to identify the active profile, managed controls, extensions and sync scope. Separate browser-wide preferences, per-profile settings, site exceptions and account choices. Never infer the effective default from a missing key, a numeric value without its current definition or an obsolete preference still on disk. Do not inspect cookies, passwords, browsing history or page contents to inventory settings.

## Check what leaves the browser

- **Typing and navigation.** Separate remote suggestions, URL collection, cloud spell checking, prediction and external search improvement from submitted queries, local history suggestions and basic spell checking. Check the effect on the user's search and language workflows.
- **Reporting and advertising.** Check optional usage and crash reporting, personalization, recommendations, ad interests and measurement where supported. Preserve security checks and the effective phishing and malware protection level. A privacy preference signal does not prove that a site honored it. Do not recreate removed controls through unsupported policies.
- **Sites and extensions.** Inspect the effective grants and exceptions for location, camera, microphone, screen capture and access to page content. Limit an authorized change to the relevant site or extension. Avoid blanket restrictions that break authentication, calling, scripting, content blocking or required assistant actions.
- **Assistants and accounts.** Determine which tabs, selections, files or other context an assistant can send for inference. Distinguish those requests from diagnostics, history sync, account training and retention. Verify saved account choices separately. Do not clear saved items or turn off history to approximate a missing personalization control.
- **Search region.** Check result targeting separately from device location, language, account identity and network egress. Preserve correct preferences. Use the provider's supported regional control only for the user's genuine target; do not edit inferred location metadata or unrelated account details.

## Preserve live state

Use the supported interface for a running browser. Preferences held in memory can overwrite a direct file edit. A closed window or missing desktop entry does not prove that all writers have exited. For an authorized offline edit or restoration, verify the installed format and confirm through native process or profile-lock evidence that no writer remains, including background processes. Recheck immediately before replacement. If uncertain, defer the edit; do not stop the browser to make the edit possible.

Check the live value again after reopening the settings page. Verify persistence independently where supported and distinguish the result from account state. For a change to a site or extension, recheck the required workflow with a benign page and no private content when authorized.
