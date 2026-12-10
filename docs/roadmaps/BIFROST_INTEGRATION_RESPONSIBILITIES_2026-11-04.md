# H.E.R.E.T.I.C.: Scoped Second Brain Library

**Date:** 2026-11-04  
**Repository:** `hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion`  
**Status:** Design tasks only, no implementation changes.

## Sources of authority

- [Canonical 10,357-word master roadmap](https://github.com/hrabanazviking/bifrost-viewer/blob/main/docs/roadmaps/BIFROST_SECOND_BRAIN_MASTER_EXPANSION_ROADMAP_2026-11-04.md)
- [Full local roadmap copy](BIFROST_SECOND_BRAIN_MASTER_EXPANSION_ROADMAP_2026-11-04.md)
- Existing project source/architecture/compatibility tests. Do not mistake roadmap proposals for implemented behavior.

## Mission

Optionally use Bifröst as an external research and reference provider for embodied AI companions without replacing H.E.R.E.T.I.C.'s identity and memory systems.

## This repository's implementation work

1. Implement an optional KnowledgeProvider interface for Bifröst REST/MCP, never a mandatory database dependency.
2. Keep persistent companion memory, subjective beliefs, private chats, and factual source evidence separate.
3. Use scoped source collections for approved Norse philosophy, ritual/historical research and technical guidance, with provenance labels.
4. Do not treat heuristic Skein entity relations as certified historical truth; consult source passages.
5. Require explicit permission to write or share original dialogue, notes or memories to the knowledge corpus.
6. Provide offline fallback, bounded context selection and stale-generation notices.
7. Keep external cloud transmission subordinate to source/corpus privacy settings.

## Acceptance gates

- [ ] Bifröst integration disabled by default
- [ ] No private dialogues ingested without consent
- [ ] Source evidence preserved for each knowledge response

## Mandatory safety boundaries

- Keep project behavior, original data, and tested APIs unchanged unless an explicitly approved migration is staged, benchmarked and reversible.
- The Bifröst Viewer server owns the knowledge API, Ingest owns source writes, Skein owns derived graphs, and Skry remains read-only.
- All integrations must be optional, independently authenticated, scoped and resilient to server outages.
- Never commit live credentials, Google OAuth tokens/client secrets, API keys, Kista vault values, personal account information, downloaded private documents, full DB dumps, or runtime logs.
- Use sanitized fixtures and error/credential canary tests. Public descriptions of integrations are not claims of working connections.

## First safe engineering step

Inventory the existing implementation and any newer unpublished local work, then write a small versioned integration interface and associated synthetic tests. Maintain independent project development and review operational changes before deployment.
