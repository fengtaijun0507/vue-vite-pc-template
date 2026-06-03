# Demo Agent Vite

Vue 3 + TypeScript + Vite starter with Router, Pinia, ESLint & Prettier.

## Requirements

- Node.js >= 22

## Commands

```bash
npm install          # Install dependencies
npm run dev          # Dev server (port 5173, auto-open)
npm run build        # Type-check + production build
npm run preview      # Preview production build
npm run typecheck    # Type-check only
npm run lint         # Lint with ESLint
npm run lint:fix     # Lint and auto-fix
npm run format       # Format with Prettier
```

## Project Structure

```
src/
├── assets/          # Static assets (images, fonts)
├── components/      # Reusable components
├── composables/     # Vue composables
├── router/          # Vue Router config
├── stores/          # Pinia stores
├── styles/          # CSS variables, global styles
├── utils/           # Utility functions
├── views/           # Page-level components
├── App.vue          # Root component
├── env.d.ts         # Env variable types
├── main.ts          # App entry point
└── style.css        # Global styles
```

## Environment Variables

| Variable            | Description  | Dev default           |
| ------------------- | ------------ | --------------------- |
| `VITE_APP_TITLE`    | App title    | Demo Agent Vite       |
| `VITE_API_BASE_URL` | API base URL | http://localhost:3000 |

Files: `.env` (shared), `.env.development`, `.env.production`

## IDE Setup

Recommended VS Code extensions (auto-suggested via `.vscode/extensions.json`):

- [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) — Vue language support
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)
