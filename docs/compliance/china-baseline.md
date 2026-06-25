# China Compliance Baseline

This document is the baseline for Miaoyu product, design, engineering, and agent work involving China mainland users. It is not legal advice. Treat it as the repository rulebook until reviewed by qualified legal or compliance owners.

## Core Principles

- Collect the minimum data needed for the active feature.
- Ask for sensitive permissions at the moment of use, not at app launch.
- Use clear user-facing explanations before or during permission requests.
- Prefer local processing for photos and recognition.
- Do not expose precise location publicly.
- Keep MVP weak-UGC: no comments, no private messages, no open posting.
- Provide account deletion and permission withdrawal paths before public release.

## Data Classification

### Ordinary Personal Information

- Phone number account identifier.
- Nickname.
- System avatar choice.
- Device and app diagnostics needed for security and reliability.

### Sensitive Personal Information

- Precise location.
- Continuous movement track.
- Photos that may contain people, homes, school signs, shop signs, license plates, or location metadata.
- Account credentials, login tokens, and identity verification data.

### Local-Only Data By Default

- Original cat photos.
- Local recognition inputs.
- Draft records before sync.
- Permission education state.

### Cloud-Synced Data By Explicit Feature Need

- Cat record metadata.
- Coarse area identifiers.
- Album sync state.
- Account settings.
- Deletion and audit status.

## Permission Minimization

### Camera

- Request only when the user starts cat discovery or photo capture.
- If denied, show a clear explanation and allow manual record creation or return to home.
- Do not repeatedly prompt without user action.

### Location

- Request only when the user enters map features or asks for nearby context.
- Use coarse location where possible.
- If denied, show static map explanation or coarse public areas without blocking other features.

### Photo Album

- Request only when saving or importing an image requires it.
- Prefer platform-limited photo access when available.

### Notifications

- Request only after the user enables a reminder or notification feature.
- Do not use notification permission as an onboarding gate.

## Photo And Share Strategy

- Original photos are local by default.
- Server storage of original photos requires explicit product scope, user consent, retention rules, and review.
- Share cards must be generated from sanitized content.
- Strip image metadata before saving or sharing generated cards.
- Do not include precise location, coordinates, home address, school, workplace, or user trajectory in share cards.

## Map And Location Strategy

- Use grid, district, landmark-area, or manually curated area labels.
- Do not publicly display exact longitude or latitude.
- Do not expose other users' real-time locations.
- Do not reveal movement tracks.
- Do not identify sensitive places such as homes, schools, hospitals, or private workplaces from user records.
- Location DTOs for public sharing must be separate from internal map DTOs.

## User Content Strategy

MVP should not include open UGC surfaces:

- No comments.
- No public posting.
- No stranger private messages.
- No public profile wall.
- No location-based "nearby players" feature.

Allowed MVP identity fields:

- Limited nickname.
- System avatar.
- Account ID internal to the service.

If future versions add UGC, the project must first define reporting, complaint handling, content review, appeals, emergency response, and account enforcement workflows.

## Minors And Game Mechanics

Do not add:

- Induced sharing.
- Induced payment.
- Random paid rewards.
- Probability-based gacha.
- PvP or combat framing.
- Pay-to-win progression.

Any future gamification must receive a new compliance review.

## Account And User Rights

Before public release, the app must provide or have a documented plan for:

- Account deletion.
- Data deletion.
- Permission withdrawal.
- Personal information correction.
- Data export where applicable.
- Complaint and feedback channel.

## SDK And Third-Party Services

- Prefer domestic services compatible with China mainland deployment.
- Do not introduce new third-party SDKs without documenting purpose, data collected, retention, and user-facing disclosure.
- Overseas core dependencies require explicit approval.
- Analytics SDKs must be reviewed for data minimization and opt-out behavior.

## Required Review Triggers

Create an execution plan and request human review before changing:

- Login or account identity.
- Camera behavior.
- Location behavior.
- Photo upload.
- Share card content.
- Third-party SDKs.
- UGC features.
- Data retention.
- Account deletion.
- Production privacy policy.

## Reference Basis

Use these official materials as review anchors when this document changes:

- Cyberspace Administration of China: `移动互联网应用程序信息服务管理规定`, effective 2022-08-01.
- Cyberspace Administration of China and other departments: `App违法违规收集使用个人信息行为认定方法`.
- Cyberspace Administration of China and other departments: `常见类型移动互联网应用程序必要个人信息范围规定`.
- Cyberspace Administration of China: `互联网应用程序个人信息收集使用规定`, published 2026-01-10.

