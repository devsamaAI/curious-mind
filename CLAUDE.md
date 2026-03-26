# CLAUDE.md — CuriousMind

## Project Overview

CuriousMind is an AI-powered learning assistant that explains complex topics in simple language with real-world examples and interactive quizzes. Built with React 18 + Vite, it uses the Groq API (Llama 3.3 70B) for generating structured explanations.

**Live site**: https://devsamaAI.github.io/curious-mind

## Tech Stack

- **Framework**: React 18.2 (functional components, hooks)
- **Build tool**: Vite 5 with `@vitejs/plugin-react`
- **Styling**: Plain CSS with CSS custom properties (dark glassmorphism theme)
- **AI backend**: Groq API (`llama-3.3-70b-versatile`)
- **Deployment**: GitHub Pages via `gh-pages` package + GitHub Actions
- **Font**: Inter (Google Fonts)

## Repository Structure

```
├── public/
│   └── brain.svg              # App favicon
├── src/
│   ├── App.jsx                # Main component (all UI logic)
│   ├── main.jsx               # React entry point
│   ├── index.css              # Complete styling (~770 lines)
│   ├── services/
│   │   └── groqApi.js         # Groq API client & system prompt
│   └── data/
│       └── sampleResponses.js # Predefined topic cards & fallback data
├── .github/workflows/
│   └── deploy.yml             # CI/CD: build & deploy to GitHub Pages
├── index.html                 # HTML entry (Vite root)
├── vite.config.js             # Vite config (base: /curious-mind/)
└── package.json
```

## Commands

```bash
npm install          # Install dependencies
npm run dev          # Start dev server (Vite)
npm run build        # Production build → /dist
npm run preview      # Preview production build locally
npm run deploy       # Build + deploy to GitHub Pages
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `VITE_GROQ_API_KEY` | Yes | Groq API key for AI responses |

Create a `.env` file in the project root:
```
VITE_GROQ_API_KEY=your_key_here
```

In CI, this is provided via the `GROQ_API_KEY` GitHub secret.

## Architecture & Key Patterns

### Single-component UI
All UI lives in `src/App.jsx` as a single component with inline sub-components:
- **TopicCard** — clickable suggested-topic card
- **Message** — chat message wrapper (user or AI)
- **AIResponse** — renders structured AI output (explanation, example, exercise)
- **ExerciseBox** — interactive multiple-choice quiz with feedback
- **TypingIndicator** — loading animation
- **EmptyState** — welcome screen when no messages exist

### State management
Local React state via `useState`. No external state library. Key state:
- `messages`: array of `{ id, type: 'user'|'ai', text, response, isLoading }`
- `inputValue`: current input field text
- `isLoading`: whether an API call is in flight

### AI response flow
1. User submits a question (typed or clicked from topic cards)
2. User message appended to `messages`
3. Loading placeholder shown
4. `getAIResponse(question)` calls Groq API with a system prompt that enforces JSON output
5. Response parsed into `{ explanation, example, exercise }` and replaces the loading message
6. On error, a fallback response with suggestions is shown

### API integration (`src/services/groqApi.js`)
- Endpoint: `https://api.groq.com/openai/v1/chat/completions`
- Model: `llama-3.3-70b-versatile`
- Temperature: 0.7, max_tokens: 1500
- System prompt enforces structured JSON with `explanation`, `example`, and `exercise` fields
- Graceful fallback on API failure

### Styling conventions
- CSS variables defined in `:root` for colors, gradients, shadows
- Dark theme with glassmorphism (backdrop-filter blur)
- Gradient text effects on headings
- Responsive breakpoints: 768px (tablet), 480px (mobile)
- Animations via CSS `@keyframes` (fadeInUp, pulse, typing)

### Markdown rendering
Simple inline parsing: `**bold**` → `<strong>`, `\n\n` → `<br/>`. Rendered via `dangerouslySetInnerHTML`.

## Deployment

GitHub Actions workflow (`.github/workflows/deploy.yml`):
- Triggers on push to `main` or manual dispatch
- Uses Node 20
- Builds with `VITE_GROQ_API_KEY` from secrets
- Deploys `/dist` to GitHub Pages

## Conventions for AI Assistants

- **No test framework** is configured. There are no tests to run.
- **No linter or formatter** is configured.
- The app is a single-page React app — all component logic is in `App.jsx`.
- When adding new features, follow the existing pattern of inline sub-components in `App.jsx`.
- Styles go in `src/index.css` using existing CSS variable conventions.
- API-related logic belongs in `src/services/`.
- Static data and fallbacks belong in `src/data/`.
- The Vite base path is `/curious-mind/` — do not change without updating deployment config.
- Environment variables must be prefixed with `VITE_` to be exposed to client code.
