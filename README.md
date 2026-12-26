# PC Builder Platform

> A web app for planning a balanced PC build: pick a CPU, GPU, RAM and motherboard, see the **bottleneck** between them in real time, get smart upgrade/downgrade alternatives, and save your builds to an account.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-38BDF8?logo=tailwindcss&logoColor=white)

> **Team project.** This is the frontend. The API and bottleneck logic live in [pc-builder-backend](https://github.com/ahklsfg/pc-builder-backend).

Mismatched parts waste money: a top-tier GPU held back by a weak CPU, or fast RAM a board can't run. PC Builder scores each component, finds the weakest link, and shows how balanced the build is before you buy — then lets you save and compare builds once you sign in.

## Features

- **Live bottleneck gauge** — scores the selected CPU, GPU and RAM and shows the imbalance and its likely culprit as you change parts.
- **Compatibility-aware selection** — filters motherboards by CPU socket and RAM by memory type, so an incompatible combination can't be built.
- **Smart alternatives** — suggests a better-matched part when one component is holding the build back.
- **Saved builds** — sign in to save, revisit and delete builds; tokens are kept client-side and sent as a bearer header.
- **Polished UI** — a particle-field hero, animated gauges and a full shadcn/ui component set, styled with Tailwind.

## Tech stack

Vite · React 18 · TypeScript · shadcn/ui (Radix) · Tailwind CSS · TanStack Query · React Router · Vitest. The app talks to the Express/MongoDB backend over REST (`src/lib/api.ts`).

## Getting started

```sh
npm install
npm run dev        # Vite dev server with hot reload
npm run test       # Vitest unit tests
npm run build      # production build
```

The backend base URL is set in [`src/lib/api.ts`](src/lib/api.ts); point it at a local or deployed instance of [pc-builder-backend](https://github.com/ahklsfg/pc-builder-backend).

## Project structure

```
src/
  components/      UI: BottleneckGauge, ComponentSelector, SavedBuilds, SmartAlternatives, HeroSection …
  components/ui/   shadcn/ui primitives
  lib/             api.ts (REST client), pc-data.ts (types), utils.ts
  pages/           routed views
```

## License

[MIT](LICENSE).
