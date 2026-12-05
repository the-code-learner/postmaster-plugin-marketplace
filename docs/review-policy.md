# Marketplace review and publication policy

## Public submission, private publication authority
Anyone with a GitHub account may submit the **Submit an existing plugin** Issue Form. Submitters receive no write privileges. The plugin author maintains their own source repository and ZIP releases.

## Intake validation
Validate the manifest schema; release tag, asset digest and publisher provenance; allowed capabilities and compatibility; documentation; license; archive traversal, symlinks, size/file limits; security-relevant dependencies and source-to-package correspondence. Metadata-only review can be automated **without executing submitted code**.

## Human approval
The maintainer decides whether a plugin is official, community-reviewed, needs changes or is refused. A reviewed catalog metadata change must pin an exact immutable release asset and SHA-256, with a record of source/publisher, compatibility and requested permissions. An updated third-party ZIP is a **new artifact** and must not silently inherit trust.

## Local user consent
Marketplace approval is **not** user permission. Inside Postmaster every additional or broader permission (memories, files, mail identities, SQLite structured tables, tracking, Internet, etc.) is OFF until the instance owner approves it; unchanged grants only persist according to update policy.

## No execution in catalog CI
Never execute the ZIP in workflows with repository write tokens or secrets. Do not use privileged `pull_request_target` to run community code. Security disclosures should be made privately through repository security advisories when available.

## Initial status
No community plugin packages are currently reviewed/published. Listing approval and actual runtime execution remain blocked until the Postmaster v10 sandbox/permission system has real tests.
