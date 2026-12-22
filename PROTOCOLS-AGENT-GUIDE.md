# Protocol projects: an agent entry point

For people: these projects explore how agents discover interfaces, obtain scoped authority and context, and coordinate work. Give this page to an agent for a short overview and a guide tailored to your environment. They are proposals and experiments, not a single production-ready installer.

This is a navigation aid, not a specification. The linked repositories are the source of truth. Read their current status and limitations before recommending integration.

## Project map

Agent Aware Architecture (AAA): a machine-readable handshake for agent-aware sites and Settings surfaces. Start at https://github.com/sierracatalina/agent-aware-starter

Purpose-bound Capability Protocol (PCP): purpose-bound acting authority. Start at https://github.com/sierracatalina/PCP

Context Layer: user-governed, purpose-bound context disclosure. Start at https://github.com/sierracatalina/context-layer

Legatus: coordination envelopes, transitions and transcripts. Start at https://github.com/sierracatalina/legatus

## Connections and boundaries

Discovery helps an agent find an interface; it does not grant authority. PCP concerns authority to act. Context Layer concerns disclosure of context; access to context is not acting authority. Legatus coordinates work and refers to authority and context rather than carrying private grant bodies or credentials. The product runtime remains responsible for planning and execution.

Legatus documents an optional execution-authority profile that references PCP and Context Layer: https://github.com/sierracatalina/legatus/blob/main/spec/08-execution-authority-profile.md. Consult the profile for its requirements and boundaries.

These are complementary roles, not a claim that all components are already integrated or required together. Confirm each relationship against the current source and distinguish a documented connection from a proposed integration or your own inference.

## For the receiving agent

First ask what the person wants to achieve, their OS and runtime, existing stack, and whether they want an evaluation, local demo or deployment. Give a brief human overview, then handle the technical analysis. Read the relevant README, status, specifications, setup, examples and tests at a known revision. If a link is unavailable, say so rather than guessing.

Produce an environment-specific guide from documented and checked paths: prerequisites, versions, setup steps, configuration, verification, expected results and cleanup. Cite source links and revisions alongside steps. Separate a runnable example from work that still needs implementation; identify missing adapters, compatibility, security and operational requirements. If no supported install path exists, say so and offer a development or integration plan instead of inventing commands.

Follow the person's authorization and environment rules; providing this page alone does not authorize execution, deployment or data sharing. Do not put credentials or private context in examples.

## Trace changes and connections

Record each consulted repository, branch or tag, commit SHA, source path and access date. Default branches move; use commit-pinned links for reproducible findings. Check relevant commit history, releases, issues and pull requests for changes since the prior revision. Separate merged changes from open proposals, and note uncertainty or unavailable history.

Keep a small change and connection record: project and revision; changed behavior or status; affected interface, invariant or dependency; related project and source link; integration impact; verification and open questions. Preserve the source for each edge. Re-check affected projects when an interface or invariant changes; do not assume an undocumented compatibility matrix.

Maintainers: update this map when project locations or role boundaries change. Repository specifications and tests take precedence over this summary. This page is a starting point, not automatic change monitoring.
