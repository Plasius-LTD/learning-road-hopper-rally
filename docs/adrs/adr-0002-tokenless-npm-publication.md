# ADR-0002: Require tokenless repository publication

- Status: Accepted
- Date: 2026-12-01
- Decision: Follow Schema's reviewed GitHub-hosted npm Trusted Publishing contract.

## Context

The previous production job explicitly required a stored npm token. The owner requires tokenless releases and continued repository publishing. This package already exists in npm, so no registration exception is needed.

## Decision

Use only the exact main `cd.yml` / `production` Trusted Publisher. Remove token consumption and generated auth configuration; use distinct empty npm configs and an explicit OIDC prerequisite. Keep package build/dependency execution outside the privileged publisher and recheck current main immediately before publishing the immutable artifact. Preserve all package-specific build and verification behavior.

## Consequences

A missing trust connection or failed source/artifact gate holds publication. Operators repair the binding or pipeline and do not restore credentials. Public releases remain pipeline-only. The [design](../design/tokenless-npm-publication.md) records tests and post-release evidence requirements.
