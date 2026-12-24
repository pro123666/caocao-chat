# Cao Cao Chat · 曹操对话原型

A Chinese-language chat interface inspired by the historical figure Cao Cao, built with React, TypeScript and Vite.

## What to explore

- Responsive chat interface with conversation history stored in the browser.
- Streaming text responses and an animated character that provides visual feedback while waiting.
- A server-side chat endpoint for the production build.

## Inspect the UI locally

```sh
npm install
npm run dev
```

Open the development URL printed by Vite. Rendering the interface does not require a model request; generating a live response requires provider configuration.

## Build

```sh
npm run build
npm run preview
```

The preview is the frontend build, not a complete live API deployment. The project includes a Vercel-style [server endpoint](api/chat.js) for the production chat flow. Keep provider credentials on the server; never put secrets in a public frontend build or commit them to Git. Live availability is not verified here.

## Code map

- [src/components/](src/components/) — chat UI and animated mascot
- [src/api.ts](src/api.ts) — request and stream handling
- [api/chat.js](api/chat.js) — server-side provider integration

Explore this as an interface prototype; the character's dialogue is AI-generated, not historical fact.
