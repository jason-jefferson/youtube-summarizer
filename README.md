# YouTube AI Knowledge Hub

[![CI](https://github.com/jason-jefferson/youtube-summarizer/actions/workflows/ci.yml/badge.svg)](https://github.com/jason-jefferson/youtube-summarizer/actions/workflows/ci.yml)

An interactive, local-first React & TypeScript web app for turning YouTube tutorials into a structured personal knowledge base—combining an embedded YouTube player with multi-format AI summaries, clickable `[MM:SS]` timestamp seeking, implementation checklists, and a code/prompt scratchpad.

## Features

- **Dual Workspace Views**
  - **Grid Library View**: Browse saved tutorials with thumbnails (via same-origin dev proxy with direct `i.ytimg.com` fallback), watch-status badges, favorite toggles, topic tags, summary format pills, and action completion bars.
  - **Split-Screen Theater Workspace**: Sticky embedded YouTube player beside a tabbed workspace for Summaries, Checklists, and Notes & Code Scratchpad.
- **Multi-Format Summaries & Inline Editing**: Store and switch between six summary formats (`Actionable Advice`, `Quick TL;DR`, `Key Takeaways`, `Timestamped Breakdown`, `Step-by-Step Guide`, `Targeted Q&A`) with built-in Markdown editing (`Write` / `Preview`) and confirmed single-tab deletion.
- **Clickable `[MM:SS]` Timestamps & Rich Markdown**: Automatically turns `[MM:SS]`, `(MM:SS)`, and `HH:MM:SS` markers across summaries and notes into jump buttons that seek and play the embedded video without reloading—while rendering headings, lists, `**bold**`, `*italic*`, inline code, and fenced code blocks.
- **Action Checklists & Code Scratchpad**: Track real-world implementation steps per video, jot timestamped personal notes with live preview, and keep terminal commands, code templates, or LLM system prompts ready for one-click copy.
- **Built-In Gemini AI + Paste-from-Chat Mode**: Auto-fetch titles and channels via Noembed OEmbed and generate structured JSON summaries/checklists/tags with Gemini (`gemini-3-flash-preview` + Google Search grounding), or copy a ready-made prompt and paste summaries from any external AI chat with zero API keys required.
- **Local-First Persistence, JSON Backups & Optional Cloud Sync**: Auto-saves library data, Dark/Light theme, and optional Gemini overrides to `localStorage`; supports schema-validated `.json` file upload/export, Markdown export per video, reset to the 3 pre-populated seed tutorials, and optional debounced Firebase Cloud Firestore sync (`Local Saved` vs `Cloud Synced` indicator).
- **Instant Search & Multi-Faceted Filters**: Filter in real time across titles, channels, tags, summaries, checklists, notes, and code snippets by status, favorites, summary format, or `#Topic` tags.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | React 19, TypeScript 5.9 (strict mode) |
| Build & Styling | Vite 8, Tailwind CSS v4, Lucide React |
| AI & Metadata | Google Gemini API (`gemini-3-flash-preview`), YouTube IFrame JS API, Noembed OEmbed |
| Persistence | Browser `localStorage` (default), optional Firebase Auth & Cloud Firestore |
| Quality & CI | Vitest, React Testing Library, ESLint 10, GitHub Actions |

## Prerequisites

- **Node.js 22+** and **npm**

## Quick Start

```bash
git clone https://github.com/jason-jefferson/youtube-summarizer.git
cd youtube-summarizer
npm install
npm run dev
```

Open `http://localhost:5173` in your browser. The app works immediately with 3 pre-populated tutorials, `localStorage` auto-save, manual Paste Summary mode, and JSON backups—no API keys or cloud accounts required.

## Configuration (Optional)

Copy `.env.example` to `.env.local` to configure Gemini AI generation or Firebase Firestore sync:

```bash
cp .env.example .env.local
```

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `VITE_GEMINI_API_KEY` | No | *(empty)* | Google Gemini API key for in-app AI summary generation (can also be set per browser in the **Settings** modal) |
| `VITE_GEMINI_MODEL` | No | `gemini-3-flash-preview` | Gemini model ID used for summary generation |
| `VITE_FIREBASE_CONFIG` | No | *(empty)* | JSON-stringified Firebase web app config for optional Firestore cloud sync |
| `VITE_APP_ID` | No | `yt-ai-summary-dashboard` | Firestore collection namespace when cloud sync is enabled |

> **Security Note:** Client-side `VITE_GEMINI_API_KEY` and browser Settings overrides are intended for **local personal use**. Before hosting publicly (for example on Google Cloud Run), move Gemini calls behind a server-side `/api/summarize` proxy backed by Secret Manager. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#cloud-run-migration-checklist-future-deployment).

## Common Workflows

1. **Add a Video Summary**: Click **Request AI Summary**, paste a YouTube URL or 11-character video ID (title/channel auto-fill), pick a format, and either generate with Gemini AI or switch to **Paste Summary from Chat**.
2. **Jump via Timestamps**: Click any `[MM:SS]` badge in a summary or personal note to open Theater Split-View and seek the embedded player to that moment.
3. **Edit Summaries Inline**: Inside Theater Split-View, click **Edit** on any summary format tab to refine Markdown with a live `Write` / `Preview` toggle.
4. **Backup & Restore**: Open the **Backup** modal (database icon) to download a `.json` backup, upload/paste a `.json` file (validated before import), or reset to the 3 default seed videos.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server (includes `/api/yt-thumb` same-origin thumbnail proxy) |
| `npm run lint` | Run ESLint across all TypeScript and React files |
| `npm run typecheck` | Run strict TypeScript typechecking (`tsc --noEmit`) |
| `npm test` | Run Vitest unit tests once |
| `npm run test:watch` | Run Vitest in interactive watch mode |
| `npm run build` | Run typecheck and build the production bundle in `dist/` |
| `npm run preview` | Serve the production build locally |

## Project Structure

```text
.
├── .env.example
├── .github/workflows/ci.yml      # CI: lint, typecheck, test & build on main and PRs
├── docs/ARCHITECTURE.md          # Full feature spec, Video Data Model & Cloud Run plan
├── eslint.config.js
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts                # Vite + Tailwind v4 + /api/yt-thumb dev/preview proxy
├── vitest.config.ts
└── src/
    ├── App.tsx                   # Top-level state, persistence & modal orchestration
    ├── main.tsx                  # React root mount
    ├── index.css                 # Tailwind CSS v4 styles
    ├── components/               # Grid/Theater views, panels, Markdown renderer & modals
    ├── data/                     # Summary format definitions & 3 pre-populated seed videos
    ├── services/                 # localStorage, debounced Firestore sync, Gemini & OEmbed
    ├── test/                     # Vitest + Testing Library setup
    ├── types/                    # Strictly typed domain & UI models
    └── utils/                    # YouTube URL/timestamp helpers, Markdown & JSON validation
```

## Testing & CI

Unit tests run with **Vitest** and **React Testing Library**, covering:
- YouTube URL/ID parsing, thumbnail candidate URLs, embed builders, and timestamp math (`src/utils/youtube.test.ts`)
- JSON backup schema validation and normalization (`src/utils/validation.test.ts`)
- `localStorage` persistence, corruption recovery, theme, and Gemini settings (`src/services/storage.test.ts`)
- Markdown and clickable timestamp rendering (`src/components/RichSummaryRenderer.test.tsx`)

GitHub Actions (`.github/workflows/ci.yml`) automatically runs `npm ci`, `npm run lint`, `npm run typecheck`, `npm test`, and `npm run build` on pull requests and pushes to `main`.

## Architecture & Roadmap

For the complete Video Data Model JSON schema, pre-populated seed library details, Cloud Run migration checklist, and planned features (such as Playlist Batch Import and cross-device Google Sign-In), see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).