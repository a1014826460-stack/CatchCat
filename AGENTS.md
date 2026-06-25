# AGENTS.md

This file is the operating map for AI agents working on CatchCat / Miaoyu. Keep it short. Detailed product, design, compliance, and QA rules belong in `docs/`.

## Project Goal

Miaoyu is a China mainland Android app for discovering city cats, creating a local cat album, and browsing coarse-grained cat encounter areas. The MVP should stay privacy-first, weak-UGC, and Android-focused.

## Current Harness Scope

Agents should treat this repository as the source of truth for:

- Product scope and non-goals.
- Figma MCP page boundaries.
- Privacy, permissions, and China compliance baseline.
- Execution plans for medium and high-risk work.
- Verification evidence after each change.

Do not rely on chat history as the only record of a decision. Important decisions must be written into versioned docs.

## Tech Direction

- Mobile: React Native Android first.
- Language: TypeScript.
- Backend: domestic cloud services preferred.
- Login: phone number first; WeChat and QQ may follow after explicit planning.
- Recognition: local image recognition by default.
- Map: coarse grid or area-level location, never precise public coordinates.

## Hard Boundaries

Do not introduce or design the following unless the task explicitly says so and the change has human approval:

- Google, Apple, Firebase, or other core overseas service dependencies.
- Upload of original cat photos with location metadata.
- Public precise longitude or latitude.
- Other users' real-time location or movement tracks.
- Comments, private messages, open community posting, ranking battles, PvP, gacha, or pay-to-win mechanics.
- Production deployment or production configuration changes.
- Changes to privacy, permission, account deletion, or data retention rules.
- Direct modification of approved Figma design system components.

## Permission Levels

- Green: read code and docs, draft docs, run tests, update the current feature branch.
- Yellow: change business code, API contracts, Figma draft pages, or migration drafts. Must include verification evidence.
- Red: production deployment, formal database migration, privacy policy, permission strategy, payment, precise map strategy, design system master components. Must wait for human approval.

## Standard Workflow

Before changing files:

1. Read the relevant docs under `docs/`.
2. Confirm the task has scope, non-scope, acceptance criteria, test method, compliance limits, and rollback path.
3. Create an execution plan first if the task touches login, account, permission, camera, local AI, map, database schema, third-party SDKs, release, or compliance logic.

After changing files:

1. Run the relevant checks.
2. Record what was verified.
3. State any checks that could not run.
4. Do not claim completion when verification failed or was skipped.

## Key Docs

- Product brief: `docs/product/product-brief.md`
- MVP PRD: `docs/product/mvp-prd.md`
- Compliance baseline: `docs/compliance/china-baseline.md`
- Figma MCP runbook: `docs/design/figma-mcp-runbook.md`

## Documentation Rules

- `AGENTS.md` is a map, not a product encyclopedia.
- Detailed facts belong in focused docs.
- Generated artifacts belong under `docs/generated/` or package-specific generated paths.
- Every failed agent run that reveals a repeatable risk should become a harness improvement record, a new check, or an updated rule.

