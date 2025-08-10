# ZenRead - Read-It-Later Standalone App PRD

## Positioning
- ZenRead is a focused Read-It-Later app delivering minimalist reading and annotation.
- Managed in parallel with `yourPXO`. While `yourPXO` already embeds ZenRead capabilities, ZenRead serves users who prefer a dedicated reading workflow.
- Integrates `byenatOS` to map reading data into HiNATA and continuously evolve the PSP (Personal System Prompt).
- When the same account is used across multiple `byenatOS`-enabled apps (`yourPXO`, `ZenRead`, `ZenNote`), a single shared HiNATA repository and PSP is used by default (account-level). An optional App-level Overlay can be composed on top.

## Target Users
- Heavy readers and information consumers
- Users who want Pocket/Instapaper bi-directional sync
- Users who prefer single-purpose apps

## Core Capabilities
1) Capture
- One-tap URL saving, system share sheet, clipboard watcher
- Bi-directional sync with Pocket/Instapaper (dedupe and conflict merge)

2) Reading & Annotation
- Offline reading, typography/themes, auto progress save
- Highlight, underline, notes; export to Markdown/PDF

3) HiNATA Mapping (byenatOS)
- Rule: ArticleTitle/Selection → `Highlight`; FullText/Notes → `Note`
- Metadata: `Source=zenread`, `Tag=[reading, source]`, `Access=Private` (default)
- Local operators: summarization, tag suggestion, embeddings, validation

4) Retrieval & Organization
- Full-text search, filter by tag/time/source, intelligent clustering
- Reading stats & preference profiling (for PSP)

## Integration & Sharing Policy
- Account-level Sharing (default): `yourPXO`, `ZenRead`, `ZenNote` share one HiNATA and PSP under the same account.
- App-level Overlay (optional): ZenRead-specific output style, summary length, reading preferences.
- PSP Scope: `Scope=account` (default) or `Scope=app` (Account PSP + ZenRead Overlay).

## Key Flows (Overview)
1) Save article → basic HiNATA → local enhancement → validation → persist (account-level)
2) Read with highlights/notes → incremental HiNATA updates → PSP iteration
3) Sync with Pocket/Instapaper → dedupe/conflict merge → consolidated HiNATA

## Non-functional
- Privacy: local-first, E2E encryption; no user identifier sent to `byenatOS`
- Performance: open list < 300ms; offline capable; batch ingestion & background enhancement

## Relation to yourPXO
- `yourPXO` embeds ZenRead RIL capability; ZenRead is a standalone pro reading app. Both share the same HiNATA/PSP under the same account, acting as multiple inputs to one knowledge base.

## Parallel Positioning & Choice Guide
- **All-In-One workflow**: Choose `yourPXO` to complete capture–read–write in one app.
- **Focused Read-It-Later**: Choose `ZenRead` for minimalist reading and annotation.
- **Seamless switching**: With the same account, all three apps share one HiNATA and PSP (account-level) by default; switch freely without data migration.
- **App-level Overlay**: Optionally enable `ZenRead` reading-preference Overlay without breaking account-level PSP.

## Cross-App Seamlessness (Shared HiNATA/PSP)
- **Login & sharing**: When switching from `ZenRead` to `yourPXO` under the same account, all HiNATA and PSP derived from highlights/notes are immediately available.
- **Scope policy**: Default `Scope=Account`. If `Scope=App` is configured, compose `ZenRead` Overlay on top of Account PSP.
- **Consistency**: Cross-app captures/annotations follow mapping rules, ensuring consistent retrieval, clustering, and AI context.

## AI Chatbot Personalization (via PSP)
- Reading preferences, summary length, and annotation style feed into the shared PSP; AI chats in `yourPXO` or other `byenatOS` apps inherit them by default.
- With App-level Overlay enabled, AI uses "Account PSP + ZenRead Overlay" for reasoning and generation.
