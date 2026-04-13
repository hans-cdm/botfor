# Workspace

## Overview

Minecraft Bot Control Panel — a web dashboard to control a Mineflayer-based Minecraft bot. Connect the bot to any server, move it around, chat, attack, dig blocks, and monitor its status in real-time.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5 + tsx (dev server)
- **Bot library**: mineflayer
- **Validation**: Zod (`zod/v4`), Orval codegen
- **Frontend**: React + Vite, Tailwind CSS, wouter router, TanStack Query
- **API codegen**: Orval (from OpenAPI spec)

## Architecture

- `artifacts/api-server` — Express backend with mineflayer bot management (`src/lib/botService.ts`)
- `artifacts/minecraft-bot` — React frontend dashboard
- `lib/api-spec/openapi.yaml` — API contract (bot control endpoints)
- `lib/api-client-react` — Generated React Query hooks
- `lib/api-zod` — Generated Zod validation schemas

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## Bot Features

- Connect/disconnect to any Minecraft server (offline auth)
- Move with WASD controls
- Jump, attack nearest entity
- Send chat messages
- View real-time inventory, nearby players, position
- Live activity log console

## Notes

- API server uses `tsx` for dev (esbuild had resource issues in this environment)
- Bot state is in-memory (no database needed)
- lib/api-zod index only exports from `generated/api.ts` (types barrel was removed due to conflicts)
