# Changelog

## Unreleased

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.7.5] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.7.4] - 2026-12-13

- Refresh npm dependencies and qualify the published Schema 1.5.8 contract and registry integrity baseline.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.7.3] - 2026-12-06

- Refresh published Plasius dependency baselines and supported npm resolutions; qualify Schema 1.5.7 with the exact registry-integrity regression and current dependency documentation.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.7.2] - 2026-12-02

- Patch the compatible development process-launcher lock entry and retain installed argument-parser/child-process regressions (#95).

- Align the tokenless publication client, final main check and isolated npm configuration with the Schema release contract (#95).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.7.1] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.7.0] - 2026-11-11

- **Added**
  - Separate opt-in registry for two feedback review reads and three explicit transitions, with action-level gates and bounded actor-free metadata.

- **Changed**
  - Require the published `@plasius/schema` 1.5.0 baseline for the workflow contract.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.6.7] - 2026-10-18

- Refresh npm dependencies and the published Schema 1.4.7 contract baseline, retaining registry integrity and feedback-contract regression checks (weekly maintenance, 2026-10-18).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.6.6] - 2026-10-11

- Refresh npm dependencies and the published Schema 1.4.6 contract baseline, retaining registry integrity and feedback-contract regression checks (weekly maintenance, 2026-10-11).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.6.5] - 2026-10-04

- Refresh npm dependencies and the published Schema 1.4.5 contract baseline, retaining registry integrity and feedback-contract regression checks (weekly maintenance, 2026-10-04).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.6.4] - 2026-09-28

- Refresh npm dependencies and published Plasius package baselines after upstream releases (2026-09-28).
- Update the direct schema contract test and documentation to the verified schema 1.4.4 registry artifact.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.6.3] - 2026-09-07

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed the governed asset contract dependencies to the latest published
    `@plasius/asset-contracts` `0.4.1` and `@plasius/asset-mcp` `0.1.8` releases.

- **Fixed**
  - Disabled package-manager cache finalization and bounded validation runtime.
  - Required confirmed release metadata PR merge state before continuing,
    including successful-but-queued merge commands and bounded failure handling.
  - (placeholder)

- **Security**
  - Restricted all CI jobs to trusted repository pushes on explicit self-hosted
    Linux/X64 capacity, with no hosted fallback or PR-head execution.
  - Restricted scheduled dependency validation to main on the same capacity.

## [0.6.2] - 2026-08-31

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed the direct `@plasius/schema` dependency and registry lock to 1.4.3.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.6.1] - 2026-08-31

- **Added**
  - Exposed the canonical ChatGPT file attachment and paired rights-attestation
    schema for `resolve_model_request`, including PVOX result metadata.

- **Changed**
  - Aligned model discovery with `@plasius/asset-mcp 0.1.7` and
    `@plasius/asset-contracts 0.4.0` while preserving all eight tool names and
    compatibility surfaces.
  - Advanced the additive MCP Admin registry contract to `2026-08-31.v9` and
    included the canonical PVOX feature flag in model-resolution context.

- **Fixed**
  - Updated the en-GB resolution description so strict canonical translation
    validation remains fail closed without making discovery unusable.

- **Security**
  - Kept attachment acquisition, rights, PVOX, OAuth, capability, and rollout
    metadata sourced from the pinned canonical registry without adding runtime
    access to this public-safe package.

## [0.6.0] - 2026-08-26

- **Added**
  - Added the read-only `getFeedbackGameReconstruction` descriptor for one
    canonical safe in-game reconstruction manifest backed by curated public
    assets and consented coarse renderer diagnostics.

- **Changed**
  - Advanced the additive MCP Admin registry contract to `2026-08-26.v8` and
    added the canonical `FeedbackGameReconstructionManifestSchema` source
    identity plus an en-GB action description.

- **Fixed**
  - (placeholder)

- **Security**
  - Restricted reconstruction reads to exact lowercase UUIDv4 point lookups
    under the existing default-off `feedback.mcp.enabled`, `mcp:access`, and
    `admin.feedback.read` controls, with no list, scan, query, or mutation
    contract.
  - Explicitly excluded client pixels and request telemetry in addition to
    narrative, reporter correlation, binary images, URLs, and direct storage
    references; the route metadata requires a uniform not-found response for
    absent, expired, or unavailable manifests.

## [0.5.1] - 2026-08-20

- **Added**
  - Added public-safe discovery and schema metadata for all eight canonical
    snake_case model-resolution tools, their authenticated `mcp://models/...`
    resources, JSON-RPC `tools/call` execution, en-GB descriptions, and model
    contract context with bounded verification notes.

- **Changed**
  - Advanced the additive MCP Admin registry contract to `2026-08-20.v7` and
    pinned `@plasius/asset-mcp 0.1.6` plus `@plasius/asset-contracts 0.3.1` as
    the canonical model tool and schema sources.

- **Fixed**
  - Completed the model-family OAuth discovery registry with the retained
    review and source-management scopes and added the canonical top-level
    catalog-confirm capability export.
  - Deep-froze shared model verification notes and the context schema so one
    consumer cannot mutate later discovery responses.

- **Security**
  - Preserved exact canonical OAuth scopes, capabilities, annotations, parent
    and conditional rollout flags without adding runtime access or flag
    evaluation to the public contract package.
  - Kept per-tool authorization metadata unchanged while ensuring issuer and
    protected-resource consumers can advertise every model capability scope.

## [0.5.0] - 2026-08-13

- **Added**
  - Added a privacy-safe, read-only `feedback` domain for bounded bug health,
    satisfaction, deterministic alerts, processor freshness, and
    reporter-identifier-free structured feedback entries.
  - Added stable `feedback.mcp.enabled` rollout and `admin.feedback.read`
    capability metadata, complete action-level `mcp:access` plus
    `admin.feedback.read` OAuth scope metadata, unified fail-closed access
    requirements, en-GB descriptions, and machine-readable privacy exclusions
    and bounds.
  - Added canonical packet, aggregate, advisory, diagnostics, and
    processor-checkpoint projections with direct package-schema parity
    coverage.

- **Changed**
  - Advanced the additive MCP Admin registry contract to `2026-08-11.v6`
    while preserving all v0.4.0 Token reporting and adjustment domains.
  - Modelled structured-entry filters as exact `packetType` variants so bug
    and review filters cannot be combined.
  - Replaced the staged source projection with direct registry consumption of
    published `@plasius/schema ^1.4.0` canonical schema identities and closed
    vocabularies.

- **Fixed**
  - (placeholder)

- **Security**
  - Closed every feedback-specific input and output object projection with
    `additionalProperties: false` so undeclared fields cannot cross the
    Admin/MCP contract boundary.
  - Made account, network, session, user-agent, locale, client-time, referrer,
    credential, financial, government, filename, dimension, warning,
    coordinate, adapter-identity, and model-artifact exclusions
    machine-readable.
  - Kept narrative, reporter correlation, binary images, storage references,
    raw URLs, unrestricted scans, and mutations outside the public contract.
  - Raised transitive `brace-expansion`, `nanoid`, and `postcss` override
    floors to remediate the current high-severity development-tool advisories.

## [0.4.0] - 2026-08-08

- **Added**
  - Added public-safe, read-only `get_admin_token_economy_overview`,
    `list_admin_token_wallet_balances`, `list_admin_token_activity`, and
    `get_admin_token_trends` descriptors with exact aggregate balances,
    bounded pseudonymous rows, privacy-suppressed trends, and explainable
    anomaly metadata.

- **Changed**
  - Advanced the additive MCP Admin registry contract to `2026-08-08.v5` and
    exposed action-level OAuth scope, capability, rollout, read-only, and
    identity-resolution metadata.

- **Fixed**
  - (placeholder)

- **Security**
  - Token reporting contracts exclude raw financial/identity identifiers,
    provider-specific sources, small-cohort trend values, identity resolution,
    and mutation actions; global projection freshness uses canonical sequences.

## [0.3.1] - 2026-08-01

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - Made release-preparation merge retries independent of repository auto-merge so required checks can settle without enabling repository-wide auto-merge.
  - Prevented the immutable publication bundle check from treating grep's
    expected early exit as a tar failure under `pipefail`.
  - Made npm publication consume the immutable tarball as an explicit local
    path instead of allowing npm to parse it as a Git dependency specifier.
  - Prevented release preparation from reusing an unpublished package version
    when its existing immutable tag points behind current main; the workflow
    now cuts the requested next version instead.

- **Security**
  - (placeholder)

## [0.3.0] - 2026-08-01

- **Added**
  - Added owner-only Token wallet/activity reads and dual-approved credit,
    rejection, and compensating-reversal MCP descriptors, including explicit
    finance capabilities and OAuth resource scopes (task #51).

- **Changed**
  - Advanced the additive MCP contract to `2026-04-28.v4` so discovery clients
    can identify the governed Token adjustment family.

- **Fixed**
  - (placeholder)

- **Security**
  - Replaced token-based npm publication with a two-phase exact-main OIDC workflow, immutable tarball/SBOM hand-off, isolated pull-request validation, and fail-closed integrity checks.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - (placeholder)

## [0.2.9] - 2026-07-13

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)
  - Consume the RFC-remediated `@plasius/translations` release (task #39).

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.8] - 2026-07-02

- **Added**
  - (placeholder)

- **Changed**
  - Deprecated legacy MCP admin env-name constants while preserving source compatibility; rollout action contracts continue to use stored feature-flag identifiers.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.7] - 2026-06-30

- **Added**
  - Governed asset catalog, source, pipeline, and review MCP discovery
    descriptors for the hosted Plasius backend MCP surface.

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.6] - 2026-06-28

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed development dependency baselines to `@types/node@25.9.4`, `@typescript-eslint/*@8.62.0`, and `eslint@10.6.0` while keeping Node typings aligned with the supported Node 24 runtime line.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.5] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.4] - 2026-06-22

- Added `en-GB` translation keys/defaults for MCP admin action,
  verification, and manifest descriptions.
- Added `descriptionKey` and `descriptionDefault` metadata to MCP action and
  verification descriptors while preserving existing `description` values.
- Restored the package CD workflow so protected main releases are prepared by PR
  and published without direct branch pushes.
- Restored the repo governance companion files (`WORKFLOW.md`,
  `FLAGS_AND_CAPABILITIES.md`, and `NFR.md`) and linked them from the README.
- Updated the published MCP admin contract package to the current v3 site
  registry, including tuple-based capability descriptors plus bounded
  analytics and user-aggregation whitelist surfaces.
- Added governance baseline companion docs to restore missing repository
  requirements (`NFR.md`, `WORKFLOW.md`, and `FLAGS_AND_CAPABILITIES.md`).
- Removed private repository issue references from public governance docs.


[0.2.4]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.2.4
[0.2.5]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.2.5
[0.2.6]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.2.6
[0.2.7]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.2.7
[0.2.8]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.2.8
[0.2.9]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.2.9
[0.3.0]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.3.0
[0.3.1]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.3.1
[0.4.0]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.4.0
[0.5.0]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.5.0
[0.5.1]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.5.1
[0.6.0]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.6.0
[0.6.1]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.6.1
[0.6.2]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.6.2
[0.6.3]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.6.3
[0.6.4]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.6.4
[0.6.5]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.6.5
[0.6.6]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.6.6
[0.6.7]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.6.7
[0.7.0]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.7.0
[0.7.1]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.7.1
[0.7.2]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.7.2
[0.7.3]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.7.3
[0.7.4]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.7.4
[0.7.5]: https://github.com/Plasius-LTD/mcp-admin-contracts/releases/tag/v0.7.5
