# Marketplace security and trust boundaries

The official catalog is a **curated metadata index**, not a safe execution sandbox. The marketplace can vouch for a reviewed artifact digest and publisher but cannot guarantee the software is free of vulnerabilities.

A plugin can ask Postmaster for internal access to memories, skills, Files, contacts, email identities, tracking statistics, structured SQLite tables, task scheduler and network. These are **Postmaster permissions**, distinct from permissions an external provider grants via OAuth. All core-data permissions start denied, while plugin-private storage may be available by default.

New or broader permissions require human re-approval when the artifact changes. A different publisher, artifact signature or update endpoint triggers distinct trust review. The supervisor must provide a non-forgeable plugin identity, enforce resource ownership and isolate filesystem/network access at the operating-system boundary.

ZIP filenames, paths and symbolic links must be inspected. Never grant untrusted ZIPs direct raw core `/data`, credentials, SMTP/IMAP passwords, master keys, Docker socket or administrator update tokens. Tracking data can include recipient information and raw IP addresses, which require fine-grained scopes.

This is a design/initial catalog. Runtime isolation: https://github.com/the-code-learner/mail-task-mcp-server/issues/136
