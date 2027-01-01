# Machine privacy

## Define the boundary

Identify the OS, device ownership, management status and session type. Establish which user, profile and filesystem the available tools can actually inspect. A container, remote shell, virtual desktop and its host can have different permissions, storage and policies. Do not inspect other users' private data or infer the host's state from a guest. Use native settings and management views for the detected platform. If they are inaccessible, state which check needs a person or administrator.

## Check exposure by recipient

For a machine-wide audit, cover each applicable group. Start with metadata and effective permissions. Follow a finding to the component that owns it; do not inventory personal content.

- **People with device access.** Check screen lock, visible notifications, shared sign-ins and whether storage and backups have appropriate protection when the device is lost. Distinguish protection at rest from access while signed in. Do not retrieve recovery material.
- **Other local users and processes.** Identify sensitive stores such as credentials, agent history, logs, crash dumps, shell history and configuration backups by role. Check effective ownership, inherited access, parent traversal, shared locations and linked targets. Account for platform access lists and group membership. A permissive-looking file mode alone does not establish who can read it. Do not open secrets to prove exposure.
- **Applications and extensions.** Review grants for files outside the workspace, camera, microphone, screen capture, input monitoring, location, contacts and clipboard as supported. Compare persistent grants with required tasks and recent access indicators. Distinguish permission to collect from observed use.
- **OS and application vendors.** Inspect optional diagnostics, personalization, advertising, search suggestions, activity history and cloud processing. Distinguish required security updates, anti-abuse checks and managed monitoring from optional uploads. Check settings separately for each relevant profile.
- **Other devices and services.** Check which folders, clipboard data, preferences and backups sync, who can access shared items, and where remote sessions run. Review approved remote access, background agents, login items and scheduled jobs through native status and permissions. Check whether they forward logs or inherit different settings from interactive apps. A running service alone does not establish that data was transferred.

## Select the least disruptive remedy

Prioritize confirmed unintended access or export over hypothetical exposure. Match the remedy to the recipient: reducing diagnostic content does not restrict local readers; tightening local access does not recall synchronized copies. Prefer a scoped control over changing an entire account, directory tree or service. For permission changes, establish the intended readers and required automation first, preserve inheritance where needed, and verify both authorized access and the intended restriction. Do not apply universal permission modes or recursive changes.

If a remedy affects recovery, availability, management policy, other users or existing copies, identify the impact and owner before proposing it. Do not treat a privacy audit as authority to perform it. An unavailable desktop control on a headless system is a coverage gap only if that component exists and is in scope.
