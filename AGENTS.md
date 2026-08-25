# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project

Business proposal generator (2023): Next.js 13 App Router SPA with Jodit
rich text editor, reusable proposal templates and print-ready output.

## Commands

```bash
npm install
npm run dev     # http://localhost:3000
```

## Structure

- `src/app/proposta`: proposal editing flow
- `src/app/modelo`: proposal templates
- `src/components`: shared UI
- `src/config`: app config

## Rules for agents

- Docs-only maintenance phase: no dependency upgrades or runtime behavior changes
