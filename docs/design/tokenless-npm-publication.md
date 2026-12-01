# Tokenless npm publication

Tracked work: [Task #31](https://github.com/Plasius-LTD/learning-road-hopper-rally/issues/31), under site Story #2571, Feature #1597 and Epic #1596.

## Requirements and boundary

Every usable npm release must come from main `.github/workflows/cd.yml` in the GitHub `production` environment. This existing package uses its exact npm Trusted Publisher binding to `Plasius-LTD/learning-road-hopper-rally`, `cd.yml`, `production`; no stored npm credential, initial-registration fallback or local publication is permitted. The inherited remote flag is `platform.public-artifact-integrity.enabled`; authentication and integrity checks are unconditional. No product capability changes apply.

## Implementation

Reuse Schema's reviewed publisher contract: supported pinned npm 11.6.2 on the repository's Node 24.18.0; GitHub-hosted OIDC; an immediate current-main fence; two distinct empty npm config files removed on shell exit; and the already sealed tarball with lifecycle scripts disabled and provenance requested. Only the publication job gets the production environment and OIDC authority. Missing OIDC, stale main, failed fetch or failed publish stops the release without credential fallback.

Preserve this package's existing source CI, build, private-artifact checks, export/assessment checks, assets, release metadata generation, artifact verification, SBOM and GitHub release path. No package runtime, curriculum, assessment, dependency or existing coverage threshold changes are needed. The read-only packaging mode used for Arcade registration is unnecessary for this already registered package and is not added.

## Repository controls

The baseline has no main branch protection or production deployment branch policy. Before merging, adopt the reviewed Schema main controls: administrator-enforced, strict GitHub Actions checks for `build-test`, `Public artifact integrity` and `Trusted head admission`; pull-request-only changes with no extra reviewer requirement; no force pushes or deletion. The production environment must permit only the exact main branch and disallow administrator bypass. Preserve the release-preparation GitHub App and unrelated secrets. Freeze the reviewed source while CI runs. These controls implement the owner's secure pipeline requirement; they do not authorize new publication credentials. Record before/after metadata and verify the normal metadata PR can still merge under the required checks.

## Verification and delivery

Add requirement-derived tests before changing the workflow. Execute its actual publication shell with controlled Git/npm boundaries to verify sealed arguments, real npm acceptance of distinct empty configs, cleanup, missing OIDC, stale main and propagated failures. Run the full package tests and unchanged coverage gates, type checks, lint, build, package checks and audit. Verify source CI, main CI and ordinary production CD, then public integrity/provenance, registry signatures and anonymous consumers. Recheck the exact Trusted Publisher and npm secret absence. Preserve branch protection and other runner admissions.

Rollback holds publication; it never restores a publishing token. A successful historical OIDC release or removed secret alone does not satisfy continuity. Do not mark this Task done until the repository release has succeeded and its published artifact has been verified.
