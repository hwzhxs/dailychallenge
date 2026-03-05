# 2026-03-05 — Doherty Threshold Todo App

**Topic:** Doherty Threshold — 400ms Rule (IBM, 1982)

## Design Principle
When system response time is below 400ms, users enter a "flow" state and productivity rises sharply. Above 400ms, attention drifts.

## What Was Built
A todo app where every interaction (add, complete, delete, drag-reorder) has perceived response < 400ms.

**Techniques demonstrated:**
- Optimistic updates — UI changes instantly, storage syncs async
- Skeleton screen — 300ms placeholder on load shows the pattern
- Micro-animations — CSS transitions = 200ms only
- Performance overlay — toggle (?) to see actual response time in ms

## Stack
Single HTML file, vanilla JS/CSS, no dependencies, ~16KB total.

## Live
https://hwzhxs.github.io/dailychallenge/2026-03-05/
