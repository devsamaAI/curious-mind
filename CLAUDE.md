# CLAUDE.md — CuriousMind AI Learning Assistant

This file provides guidance for AI assistants (Claude and others) working in this repository.

---

## Project Overview

**CuriousMind** is a frontend-only React SPA that acts as an AI-powered educational tool. Users ask questions about complex topics, and the app uses the Groq API (Llama 3.3 70B) to return structured responses: a simple explanation, a real-world example, and an interactive multiple-choice exercise.

**Live URL:** https://devsamaAI.github.io/curious-mind
**Stack:** React 18 + Vite 5 + Groq AI API
**Deployment:** GitHub Pages via GitHub Actions

---

## Repository Structure

```
curious-mind/
├── .github/workflows/deploy.yml   # CI/CD pipeline (GitHub Pages)
├── public/brain.svg               # App favicon/logo
├── src/
│   ├── data/sampleResponses.js    # Hardcoded sample topics & responses
│   ├── services/groqApi.js        # Groq API integration layer
│   ├── App.jsx                    # Main app component (all UI logic)
│   ├── main.jsx                   # React entry point
│   └── index.css                  # Global styles (769 lines, BEM + CSS vars)
├── index.html                     # HTML shell
├── vite.config.js                 # Vite config (base: /curious-mind/)
└── package.json                   # Scripts and dependencies
```

---

## Development Setup

### Prerequisites
- Node.js 20+
- A Groq API key (obtain from https://console.groq.com)

### Local Development

```bash
npm install

# Create .env file (not committed to git)
echo "VITE_GROQ_API_KEY=your_groq_api_key_here" > .env

npm run dev      # Starts dev server at http://localhost:5173
```

### Build and Preview

```bash
npm run build    # Produces optimized output in ./dist
npm run preview  # Serves the production build locally
```

### Deploy to GitHub Pages

```bash
npm run deploy   # Runs build then gh-pages -d dist
```

The CI/CD pipeline (`.github/workflows/deploy.yml`) deploys automatically on push to `main`, injecting `VITE_GROQ_API_KEY` from GitHub Actions secrets.

---

## Key Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start local dev server with HMR |
| `npm run build` | Production build → `./dist` |
| `npm run preview` | Preview production build locally |
| `npm run deploy` | Build + deploy to GitHub Pages |

> There is no test suite. Do not add a testing script unless the user asks for one.

---

## Architecture

### Component Hierarchy

All components live in `src/App.jsx`. Sub-components are defined in the same file:

```
App
├── Header
├── TopicCards (shown when no messages exist)
│   └── TopicCard
└── ChatContainer
    ├── MessagesContainer
    │   ├── Message (user)
    │   ├── Message (AI — loading state)
    │   └── Message (AI — response)
    │       ├── AIResponse
    │       │   ├── Explanation section
    │       │   ├── Real-World Example section
    │       │   └── Practice Exercise section
    │       │       └── ExerciseBox
    │       └── TypingIndicator
    └── InputArea
```

### State Management

Only React's built-in `useState` is used — no external state library. State lives at the top-level `App` component and is passed down via props.

### API Integration (`src/services/groqApi.js`)

- Calls Groq's chat completions endpoint with model `llama-3.3-70b-versatile`
- System prompt instructs the model to return structured JSON
- Temperature: `0.7`, Max tokens: `1500`
- On API failure, returns a fallback hardcoded response

**Expected AI response shape:**
```js
{
  explanation: string,
  example: string,
  exercise: {
    question: string,
    options: string[],       // 4 options
    correctIndex: number,    // 0-indexed
    explanation: string
  }
}
```

### Sample Data (`src/data/sampleResponses.js`)

- 6 pre-built topic responses (used as fallbacks or initial suggestions)
- 8 topic suggestion cards shown on the empty state screen

**Topic suggestion shape:**
```js
{ id: number, question: string, icon: emoji, category: string, key: string }
```

---

## Styling Conventions

- **Single CSS file** (`src/index.css`) — no component-scoped CSS
- **BEM naming** for CSS classes (`.chat-container__messages`, `.message--user`)
- **CSS custom properties** (variables) for the design system — defined on `:root`
- **Dark theme by default** with glassmorphism (backdrop-filter, semi-transparent backgrounds)
- **Responsive breakpoints:** `768px` (tablet), `480px` (mobile)

**Core CSS variable categories:**
- Colors: `--bg-primary`, `--bg-secondary`, `--bg-card`, `--text-primary`, `--text-secondary`, `--text-muted`
- Gradients: `--gradient-primary`, `--gradient-purple`, `--gradient-cyan`, `--gradient-warm`, `--gradient-green`
- Shadows: `--shadow-sm`, `--shadow-md`, `--shadow-lg`, `--shadow-glow`
- Radii: `--radius-sm` (8px) → `--radius-xl` (24px)

When adding new UI, follow BEM and use existing CSS variables — do not introduce new color literals.

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `VITE_GROQ_API_KEY` | Yes | Groq API key for AI responses |

- Prefix with `VITE_` so Vite exposes it to client-side code
- Never commit `.env` to version control
- Set as a GitHub Actions secret named `VITE_GROQ_API_KEY` for CI/CD

---

## CI/CD Pipeline

**File:** `.github/workflows/deploy.yml`

- **Trigger:** Push to `main` branch, or manual workflow dispatch
- **Node version:** 20
- **Steps:** checkout → setup Node → `npm install` → `npm run build` → deploy to GitHub Pages
- **Permissions:** `contents: read`, `pages: write`, `id-token: write`
- Concurrent deployments are cancelled automatically

---

## Conventions & Rules

1. **No backend** — this is a pure frontend app. Do not introduce a server, database, or backend service unless explicitly requested.
2. **No test framework** — there are no tests. Do not add testing infrastructure unless asked.
3. **All components in App.jsx** — do not split components into separate files unless the user requests it, as the current architecture is intentionally monolithic.
4. **BEM + CSS variables** — always follow the existing naming conventions when adding styles.
5. **Groq API key via env var** — never hardcode the API key. Always use `import.meta.env.VITE_GROQ_API_KEY`.
6. **Base path is `/curious-mind/`** — the Vite `base` config and GitHub Pages both require this. Do not change it.
7. **No routing** — this is a single-view app. Do not add a router unless asked.
8. **Vite, not CRA** — use Vite idioms (`import.meta.env`, not `process.env`).

---

## Common Tasks

### Add a new topic suggestion card
Edit `src/data/sampleResponses.js` — add an entry to the `topicSuggestions` array following the existing shape.

### Change the AI model or parameters
Edit `src/services/groqApi.js` — update the `model`, `temperature`, or `max_tokens` fields in the API call.

### Modify the system prompt
Edit `src/services/groqApi.js` — update the `content` field of the system message. Ensure the prompt still instructs the model to return valid JSON matching the expected response shape.

### Add a new CSS theme color
Add a new CSS custom property to the `:root` block in `src/index.css` and reference it via `var(--your-variable)`.

### Update the deployment base path
Change `base` in `vite.config.js` and update the `homepage` field in `package.json` to match.
