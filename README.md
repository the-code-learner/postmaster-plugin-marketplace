# Postmaster Plugin Marketplace

The **official curated catalog** of independently versioned extensions for [Postmaster MCP](https://github.com/the-code-learner/mail-task-mcp-server).

**Status: foundation / pre-release.** There is no deployable Postmaster 10 plugin runtime yet. Catalog entries are metadata, **not automatically executable packages**.

### Where to start

Review the trust levels before evaluating an entry. A catalog record describes a candidate extension and grants no runtime permissions.
[Selected changes](./docs/project-tour/changes.md)

## How to submit an existing plugin
1. Publish your own GitHub source repository, readable documentation, a license, a versioned ZIP release and a `plugin.yaml` declaring its requirements and permissions.
2. Open **Issues → Submit an existing plugin** using the issue form. No marketplace write access, fork or PR is required.
3. Automated checks and the maintainer inspect provenance, compatibility, security, manifest permissions and release digest. Submission does **not** automatically grant listing or code execution.
4. An approved **catalog-only** change pins the reviewed ZIP version and SHA-256 digest. The plugin remains hosted and maintained by its publisher.

Community authors **never need collaborator access** to this repository. Do not put secret tokens, private keys or account information in an issue.

## Trust levels
- **Official:** publisher identity controlled by the Postmaster maintainer.
- **Community reviewed:** separately maintained plugin accepted for listing. This does **not** guarantee it is harmless.
- **Custom ZIP:** can eventually be installed by an informed user without marketplace inclusion; subject to the isolation and consent constraints in the v10 Plugin Manager.

Each version must be reviewed under its own trust and permission policy. New or broader Postmaster internal-data permissions require local user re-approval.

## Repository layout
- `catalog/index.json`: catalog version and listing references (initially empty).
- `catalog/schema/catalog-v1.schema.json`: catalog structural contract.
- `.github/ISSUE_TEMPLATE/submit-plugin.yml`: public submission form.
- `.github/ISSUE_TEMPLATE/report-plugin.yml`: reporting suspicious packages or vulnerabilities (do not disclose secrets).
- `docs/review-policy.md`: editorial/release approval policy.
- `docs/security-model.md`: trust and deployment boundaries.

## Security / release rules
The catalog must **never install or run untrusted ZIPs in GitHub Actions**, especially not with write tokens or repository secrets. A content hash proves bytes match a reviewed catalog entry, **not** safety or publisher identity on its own. Runtime sandbox/permission enforcement is tracked in [#136](https://github.com/the-code-learner/mail-task-mcp-server/issues/136).

## Related repositories
[Postmaster core](https://github.com/the-code-learner/mail-task-mcp-server) · [SDK](https://github.com/the-code-learner/postmaster-plugin-sdk) · [Plugin template](https://github.com/the-code-learner/postmaster-plugin-template) · [WhatsApp plugin](https://github.com/the-code-learner/postmaster-plugin-whatsapp).

Architecture RFC [#128](https://github.com/the-code-learner/mail-task-mcp-server/issues/128) · migration/deployment [#130](https://github.com/the-code-learner/mail-task-mcp-server/issues/130).

## Contributing
Use the GitHub Issue Form to submit a plugin. Do not request maintainer/write access. See [review policy](docs/review-policy.md).
