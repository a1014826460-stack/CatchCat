# Figma MCP Runbook

This runbook defines how agents may use Figma MCP for Miaoyu. The goal is to let agents produce useful draft design work without damaging approved design assets.

## Figma File Structure

Use four page areas:

```text
00 - Design System - Approved
01 - App Prototype - Draft
02 - App Prototype - Approved
99 - Archive
```

Agents may create additional draft pages only when the page name clearly starts with `Draft` or belongs under the draft prototype area.

## Allowed Agent Actions

Agents may:

- Create new draft pages.
- Create candidate screens in `01 - App Prototype - Draft`.
- Create component drafts for review.
- Generate alternate visual explorations.
- Add annotations explaining assumptions, risks, and required human decisions.
- Export screenshots or assets from draft nodes for implementation reference.
- Inspect approved components for usage guidance.

## Forbidden Agent Actions

Agents must not:

- Directly modify `00 - Design System - Approved`.
- Delete approved pages or approved components.
- Modify final brand logo files.
- Modify frozen compliance, permission, privacy, account deletion, or release screens.
- Move draft work into `02 - App Prototype - Approved` without human instruction.
- Replace design tokens with hardcoded one-off styles when a token exists.
- Add public precise location, real-time nearby users, comments, private messages, gacha, PvP, or paid power mechanics to screens.

## Draft-To-Approved Flow

```text
Agent creates draft
-> Agent records assumptions
-> Human reviews scope, copy, layout, and compliance
-> Human requests changes or approves
-> Approved version is copied or merged by human-controlled action
-> Implementation references approved node links
```

## Required Screen Metadata

Every draft screen should include:

- Feature name.
- Status: Draft, Review, or Approved.
- Owner or requesting task.
- Related issue or execution plan.
- Compliance notes for permissions, photos, location, or account flows.
- Target device size, starting with Android 360 x 800 when no other size is specified.

## Design Rules For Miaoyu

- Android first.
- Use warm, calm, readable UI.
- Avoid marketing-style screens for product workflows.
- Prioritize empty, loading, permission denied, and error states.
- Do not hide permission consequences in tiny copy.
- Do not use exact address or coordinate copy in public surfaces.
- Use coarse area language such as "near this block" or "around this park area" only when approved by compliance docs.
- Keep album and discovery interactions gentle, not competitive.

## Design-To-Code Handoff

Implementation tasks must include:

- Figma file link.
- Node link for each target screen or component.
- Token references or explicit statement that tokens are not yet available.
- Screen states required for implementation.
- Copy source.
- Compliance constraints.
- Screenshot or export evidence when useful.

## Verification Checklist

Before a Figma-related task is considered ready for implementation:

- Draft is in the allowed page area.
- Target Android size is represented.
- Loading, empty, denied, and error states are covered where relevant.
- Permission prompts match `docs/compliance/china-baseline.md`.
- No precise public location is visible.
- No forbidden MVP feature appears in copy or layout.
- Human approval status is clear.

