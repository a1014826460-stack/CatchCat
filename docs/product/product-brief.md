# Miaoyu Product Brief

## Positioning

Miaoyu is a privacy-first Android app for discovering cats in city life, recording personal encounters, and building a cat album over time. The product should feel warm, lightweight, and trustworthy rather than competitive or social-network-heavy.

## Target Users

- Urban cat lovers who often notice cats around campuses, neighborhoods, parks, shops, or commute routes.
- Users who want to keep a personal record of cat encounters without joining a public community.
- Users in China mainland environments where phone login, domestic services, and careful permission handling are expected.

## Core Promise

Help users turn a real-world cat encounter into a safe, personal, revisitable record:

```text
Discover a cat
-> capture or identify locally
-> save a cat encounter card
-> grow a personal album
-> optionally browse coarse encounter areas
```

## MVP Principles

- Android first.
- Local-first for photos and recognition wherever possible.
- Ask permissions only when the user reaches a feature that needs them.
- Store the minimum data needed for sync and continuity.
- Avoid public UGC complexity in MVP.
- Never expose precise location publicly.

## Product Pillars

### 1. Safe Discovery

Users can open the app, use the camera when they choose, and create a record without being forced into account creation too early.

### 2. Personal Album

The album is the main loop: collected cats, unknown cats, record types, visit count, and memory cards.

### 3. Coarse Map

The map helps users understand broad cat encounter areas. It must not become a precise tracking or "nearby users" feature.

### 4. Gentle Progress

Progress should come from observation and collection, not payment pressure, randomized rewards, rankings, battles, or social competition.

## Non-Goals For MVP

- Public feed.
- Comments.
- Private messages.
- Stranger social graph.
- Ranking leaderboard.
- Gacha or probability-based rewards.
- Paid power progression.
- Public precise cat coordinates.
- Real-time user location.
- Cloud-hosted original photo gallery.

## Success Criteria

- A user can create a local cat record quickly and understand where the data is stored.
- A user can deny camera or location permission and still continue using other parts of the app.
- The album gives a clear sense of progress without social pressure.
- Shared cards do not contain precise location or photo metadata.
- The repository contains enough written rules for agents to implement future features without guessing core boundaries.

