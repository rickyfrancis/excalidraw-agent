# Excalidraw AI Agent

An AI-assisted diagramming application built with React, Excalidraw, and Cloudflare Workers. The goal is to turn natural-language requests into useful diagrams, then evaluate and improve the agent with production-minded AI engineering practices.

> [!NOTE]
> This is a work in progress. The current starter state includes an interactive Excalidraw canvas and the initial chat interface; agent behavior will be implemented incrementally.

![Excalidraw AI Agent](./assets/screenshot.png)

## Planned capabilities

- Create and modify Excalidraw diagrams from natural-language requests
- Inspect the live canvas and use its state as agent context
- Stream responses and expose tool progress in the chat interface
- Evaluate reliability with repeatable datasets and automated scorers
- Explore context engineering, retrieval-augmented generation, and human-in-the-loop workflows

## Learning context and attribution

This guided code-along began from the [`lesson-1` starter at commit `ee26c8e`](https://github.com/Hendrixer/ai-engineering-fundamentals/commit/ee26c8e) of the companion repository for [AI Engineering Fundamentals](https://master.dev/courses/ai-engineering/), taught by Scott Moss on Master.dev.

The course lesson notes and publishing configuration are not included here. Commits in this repository document my implementation and learning progress from that starting point.

## Tech stack

- TypeScript
- React 19 and Vite
- Excalidraw
- Cloudflare Workers
- AI and evaluation tooling added progressively during development

## Getting started

### Prerequisites

- [Node.js 22](https://nodejs.org/)
- npm

If you use `nvm`, select the repository's Node version:

```bash
nvm use
```

### Install and run

```bash
npm ci
cp .dev.vars.example .dev.vars
npm run dev
```

The development server prints its local URL when it starts.

Add real credentials only to `.dev.vars`. That file is ignored by Git; keep `.dev.vars.example` limited to placeholder values.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run typecheck` | Check all TypeScript projects |
| `npm run build` | Create a production build |
| `npm run check` | Run type checking followed by a production build |
| `npm run preview` | Preview the production build locally |

## Development approach

Changes are committed in small, focused steps so the repository shows how the agent evolves. Before committing, run:

```bash
npm run check
```

No open-source license is currently provided for this guided project.
