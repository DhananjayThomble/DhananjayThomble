# GridLock — real-time multiplayer web application

[Play GridLock](https://gridlock.pro/) · [Source repository](https://github.com/DhananjayThomble/GridLock)

## Problem

A multiplayer Dots & Boxes game must synchronise moves, enforce game rules, maintain turn order and keep the experience consistent across devices and players.

## Solution

GridLock is an MIT-licensed installable browser game for two to four players. It supports private rooms, CPU opponents, matchmaking, ranked progression, tournaments, daily challenges, leaderboards, replays, guest accounts, Google sign-in and optional push notifications.

## Architecture

```mermaid
flowchart TD
  A[React client A] <-->|Socket.IO| Server[Node.js / Express server]
  B[React client B] <-->|Socket.IO| Server
  Server --> Rules[Server-authoritative game rules]
  Server --> DB[(MongoDB)]
  Server -. Optional multi-instance adapter .-> Redis[(Redis)]
```

| Layer | Implementation |
| --- | --- |
| Client | React, Vite, Tailwind CSS, React Router |
| Server | Node.js, Express, Socket.IO |
| Persistence | MongoDB, Mongoose, optional Redis adapter |
| Authentication and notifications | Google OAuth, JWT cookies, Web Push |
| Testing and operations | Jest, Vitest, Playwright, GitHub Actions, PM2, Nginx |

## Engineering decisions

- Validate moves and calculate game state on the server rather than trusting the client.
- Use Socket.IO rooms to distribute authoritative state.
- Keep guest play accessible and support account-based progression.
- Allow optional Redis-backed scaling across server instances.
- Use responsive interfaces and PWA support for browser-based mobile access.

## Testing and delivery

The public repository documents backend and frontend unit tests, desktop and mobile browser smoke tests, production builds and GitHub Actions deployment. Its deployment design builds off-host and uses a constrained SSH deployment workflow with Nginx and PM2.

## Client relevance

Real-time dashboards, collaborative applications, WebSocket integrations, interactive web interfaces, multiplayer systems and progressive web apps.

## Evidence

- [Product and architecture overview](https://github.com/DhananjayThomble/GridLock/blob/main/README.md)
- [Infrastructure documentation](https://github.com/DhananjayThomble/GridLock/blob/main/INFRASTRUCTURE.md)
- [Development guide](https://github.com/DhananjayThomble/GridLock/blob/main/DEVELOPMENT.md)
- [CI workflow](https://github.com/DhananjayThomble/GridLock/actions)

[Back to portfolio](README.md)
