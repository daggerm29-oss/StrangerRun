# Stranger Run

An experimental browser-based 3D endless-runner fan project built with Next.js, React and Three.js. The game includes obstacle navigation, changing environments and optional Telegram leaderboard integration.

## Features

- Procedurally assembled track segments and obstacle mechanics.
- Three.js rendering with a React interface.
- Telegram group leaderboard integration backed by PostgreSQL and Drizzle ORM.
- Development notes and feature status in [progress.md](progress.md).

## Getting started

Use a current Node.js version, pnpm and a WebGL-capable browser.

```bash
git clone https://github.com/daggerm29-oss/StrangerRun.git
cd StrangerRun
pnpm install
pnpm dev
```

Open the local URL printed by Next.js. To build for production, use `pnpm build` and then `pnpm start`.

The Telegram and database features require separately configured credentials and infrastructure. Keep secrets out of Git.

## Project layout

- `app/` — Next.js application and API routes
- `components/game/` — game interface
- `lib/game/` — game logic and rendering
- `public/` — public assets

## Status and contributions

This is a work-in-progress project. See the progress log for completed work and outstanding device testing. Report bugs in [Issues](https://github.com/daggerm29-oss/StrangerRun/issues).

## Rights and attribution

This is an unofficial fan project and is not affiliated with the owners of Stranger Things. Names, characters and other third-party intellectual property belong to their respective owners. No open-source license is currently granted for the repository as a whole; review code and asset rights before redistribution.
