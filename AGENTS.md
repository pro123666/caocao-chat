# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single-page app: a Vite + React 19 + TypeScript chat UI for the
"曹操" (Cao Cao) persona, which streams responses from Zhipu AI (智谱 / GLM).
There is no separate backend to run during local development.

### Service / commands

Standard scripts live in `package.json` (`dev`, `build`, `lint`, `preview`):

- Dev server: `npm run dev` (Vite, serves on `http://localhost:5173`).
- Build: `npm run build` (`tsc -b && vite build`, output in `dist/`).
- Lint: `npm run lint` (ESLint flat config in `eslint.config.js`).

### Non-obvious notes

- Chat requires a Zhipu API key. In dev mode the browser calls the Zhipu
  endpoint directly using `VITE_ZHIPU_API_KEY` (read from a git-ignored `.env`
  at repo root; see `.env.example`). Without it, sending a message renders a
  graceful in-UI error ("请设置环境变量 VITE_ZHIPU_API_KEY") rather than crashing.
  Optional `VITE_ZHIPU_MODEL` overrides the default `glm-4-flash`.
- Production is different from dev: the deployed frontend posts to the serverless
  proxy `api/chat.js` (Vercel), which injects the key from the server-side
  `ZHIPU_API_KEY` env var. That path is only exercised via `vercel dev` or a real
  Vercel deploy, not via plain `npm run dev`.
- `npm run lint` currently reports pre-existing errors in
  `src/components/ChatInterface.tsx` and `src/components/MarkdownMessage.tsx`
  (exit code 1). These are unrelated to environment setup; do not treat a
  non-zero lint exit as a broken environment.
- Conversations are persisted in browser `localStorage` (`ai-chat-conversations`),
  so chat history survives reloads within the same browser profile.
