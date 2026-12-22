# Licensing

Agent Aware Architecture (`agent-aware-starter`) preserves its existing MIT license across the repository and additionally offers Apache License 2.0 (`MIT OR Apache-2.0`) for applicable software and JSON fixtures whose licensing rights are established in repository history.

## Dual-licensed software and fixtures (`MIT OR Apache-2.0`)

At your option, the following files may be used under either the [MIT License](LICENSE) or the [Apache License, Version 2.0](LICENSE-APACHE):

- `reference/index.js`
- `reference/read.mjs` and `reference/read.test.mjs`
- `reference/validate-pair.mjs` and `reference/validate-pair.test.mjs`
- `reference/api.test.mjs` and `reference/schema.test.mjs`
- `reference/historical-starter/server.js`, `reference/historical-starter/middleware/agent-handler.js`, `reference/historical-starter/package.json`, and `reference/historical-starter/public/.well-known/*.json`
- `examples/**/*.json`
- `.github/workflows/validate.yml`

Copyright (c) 2026 Sierra Catalina. If you elect Apache License 2.0 for these files, the controlling text is in [LICENSE-APACHE](LICENSE-APACHE). If you elect MIT, the controlling text is in [LICENSE](LICENSE).

Any repository file not explicitly listed in this section remains licensed under the [MIT License](LICENSE) only.

## Specifications, proposals, and prose (`MIT`)

The following non-code material remains licensed under the [MIT License](LICENSE) only, preserving existing copyright and contribution notices as recorded in repository history:

- `spec/`
- `PROPOSAL.md` and `docs/`
- `README.md`, `CHANGELOG.md`, and `LICENSING.md`
- `reference/starter-runtime.md`, `reference/historical-starter/README.md`, `schemas/README.md`, and `examples/**/README.md`
- `examples/**/llms.txt` and `reference/historical-starter/public/.well-known/llms.txt`

## Provenance-isolated files (`MIT` only, pending confirmation)

The following files remain under the existing [MIT License](LICENSE) only and are **not** dual-licensed under Apache License 2.0 at this time:

- `reference/validate.mjs` and `reference/validate.test.mjs`
- `schemas/agents.schema.json` and `schemas/ai-instructions.schema.json`
- `schemas/0.1/agents.schema.json` and `schemas/0.1/ai-instructions.schema.json` (byte-frozen `0.1` snapshots)

These files were created or materially modified in commit `711e5e1f207443cb51289aab21a26b42c8dc25b1` authored by `ren <ren@ouro.chat>`. Because repository history alone does not establish third-party or entity copyright assignment for that author identity, those files retain their existing MIT terms unless and until rights are explicitly confirmed. MIT-licensed files remain compatible for use alongside `MIT OR Apache-2.0` files in this repository.

## Prior grants, third-party material, and IETF boundary

- **Prior MIT grants preserved:** All commits, tags (including `v0.1.0`), and forks published under the MIT License retain their irrevocable MIT grant. Nothing in this file revokes prior MIT permissions or alters existing copyright and permission notices.
- **Third-party dependencies and notices:** Third-party packages referenced by manifests (such as `express` in `reference/historical-starter/package.json`), quoted standards, and linked external resources remain governed by their own licenses and notices.
- **Unmerged external pull requests:** Open external pull requests submitted before any license update are not automatically relicensed.
- **IETF submission boundary:** Repository licenses do not establish, replace, or modify IETF Internet-Draft contribution terms (including IETF Note Well, BCP 78 / RFC 5378, and BCP 79 / RFC 8179). Any future standards-track submission is governed separately.

No license grants trademark rights or implies endorsement, protocol adoption, production readiness, security certification, or warranty.
