# Miaoyu MVP PRD

## Goal

Build the first Android MVP loop for cat discovery, local album creation, and coarse map browsing while keeping privacy, permission minimization, and weak UGC as product constraints.

## MVP User Loop

```text
Open app
-> browse home
-> discover or record a cat
-> save a local encounter card
-> view album progress
-> optionally sign in for cloud sync
-> optionally browse coarse map areas
```

## In Scope

### Home

- Entry points for camera discovery, album, and map.
- Clear permission-light first impression.
- Empty and first-use states.

### Camera Discovery

- Request camera permission only when the user starts discovery.
- Support permission denied state with a clear return path.
- Use local or mock recognition in MVP.
- Let user create a cat record even when recognition confidence is low.

### Cat Record

- Record nickname or system-generated name.
- Record encounter date.
- Record broad area label, not exact coordinates.
- Store local image reference when authorized.
- Mark source as manual, camera, or imported.

### Album

- Show collected and unknown cats.
- Support basic filters such as all, recent, frequent, and unknown.
- Include empty state and loading state.
- Use mock or local data before backend contract is finalized.

### Account And Sync

- Phone login may be included only if the implementation has an execution plan.
- WeChat and QQ login are not required for the first MVP unless separately approved.
- Sync stores record metadata first. Original photo upload is not a default MVP behavior.

### Map

- Show coarse cat encounter areas.
- Request location only when the user enters the map or asks for nearby context.
- Continue to show map explanation or static areas if location permission is denied.
- Do not show exact coordinates, homes, schools, or other sensitive location details.

### Sharing

- Generate a privacy-safe share card.
- Strip metadata from generated images.
- Do not include precise location.
- Do not require public posting.

## Out Of Scope

- Public feed.
- Comments.
- Private messages.
- Follow system.
- Leaderboards.
- Public user profiles beyond minimal nickname/avatar.
- Paid items.
- Gacha, rarity draw, probability rewards.
- Real-time map tracking.
- Moderator backend.
- Production content review workflow.

## MVP Pages

- Home.
- Camera discovery.
- Recognition result.
- Create or edit cat record.
- Album list.
- Album detail.
- Map overview.
- Login.
- Account settings.
- Permission education screens.

## Data Requirements

Minimum record fields:

- `recordId`
- `catId`
- `displayName`
- `encounterDate`
- `areaGridId` or `areaLabel`
- `source`
- `imageLocalUri`
- `syncStatus`
- `createdAt`
- `updatedAt`

Do not store public precise longitude or latitude in MVP-facing DTOs.

## Acceptance Criteria

- Camera permission denial does not trap the user.
- Location permission denial does not block album or home flows.
- Album supports loading, empty, and error states.
- Share card contains no precise location and no photo metadata.
- MVP copy avoids forbidden mechanics such as gacha, PvP, pay-to-win, and nearby-player language.
- Any login, map, camera, or sync implementation has a rollback path.
- All implemented flows include verification evidence before merge.

## Rollback Expectations

- Camera discovery can fall back to manual record creation.
- Recognition can fall back to mock or low-confidence result entry.
- Cloud sync can be disabled without deleting local records.
- Map can fall back to static coarse areas or explanation-only mode.

