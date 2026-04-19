# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at http://localhost:3000
npm run build     # Build to ./build/
```

No test runner is configured in this project.

## Architecture

This is a single-page React + TypeScript app built with Vite. All game logic lives in `src/App.tsx` — there is no routing, no state management library, and no backend.

**Game mechanics** (`src/App.tsx`):
- 3 treasure boxes are rendered; one randomly contains treasure
- Clicking a box opens it: +$100 for treasure, -$50 for skeleton
- Game ends when the treasure box is found or all boxes are opened
- Sound effects: `src/audios/chest_open.mp3` (treasure) and `src/audios/chest_open_with_evil_laugh.mp3` (skeleton)
- Box images: `src/assets/treasure_closed.png`, `treasure_opened.png`, `treasure_opened_skeleton.png`

**UI components** (`src/components/ui/`): shadcn/ui components (Radix UI primitives + Tailwind). The `src` alias is `@` (e.g., `@/components/ui/button`).

**Styling**: Tailwind CSS via `src/styles/globals.css` and `src/index.css`. The amber color palette is used for the treasure-hunt theme.

**Animations**: `motion/react` (Motion library) is used for chest open/hover animations.

**Path aliases**: `@` resolves to `./src` (configured in `vite.config.ts`).
