# Marketplace security and reporting

Do not publish exploitable vulnerabilities, passwords, OAuth tokens, account identities or private data in public issues. Use GitHub private vulnerability reporting/security advisories if available or contact the maintainer privately.

The marketplace is a curated index, not a guarantee of harmless code or an installer. All package code execution must occur in the v10 host-enforced isolated runner, after per-plugin and per-operation authorization. A published ZIP or a public Issue Form never authorizes direct access to Postmaster databases, mail credentials, memories, Stored Files, tracking data or the network.

Suspicious releases may be delisted; previous ZIPs must not be silently replaced under the same approved digest. The exact artifact, publisher and permission changes must be re-reviewed. [Runtime security blocker #136](https://github.com/the-code-learner/mail-task-mcp-server/issues/136).
