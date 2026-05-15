# Financial Education Website

This repository contains an exported **design/code bundle** for the **Financial Education Website** project.  
Original Figma file: https://www.figma.com/design/kz9Z9t03p4ZMPSe68FX7CM/Financial-Education-Website

## Current status (important)

> ⚠️ **This repository is currently not runnable as-is.**
>
> The `src/` folder is missing, so `npm run dev` and `npm run build` fail until source files are restored.

Current build error:

```text
[vite:build-html] Failed to resolve /src/main.tsx from /workspace/ChatGpt/index.html
```

## What is missing

At minimum, the project needs:

- `src/main.tsx`
- `src/App.tsx`
- `src/assets/*` (if using `figma:asset/*` imports)

## Prerequisites

- Node.js 18+ (Node 20 recommended)
- npm 9+

## Run locally (after restoring `src/`)

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
```

## Recovery checklist

Use this checklist to restore buildability:

1. Restore the `src/` directory from the original export/source.
2. Confirm `index.html` points to an existing entry file (`/src/main.tsx`).
3. Run:
   ```bash
   npm install
   npm run build
   ```
4. If build still fails, verify asset imports under `src/assets`.

## Troubleshooting

### Error: `Failed to resolve /src/main.tsx`

Cause: `src/` directory missing.

Fix:
- Restore application source files.
- Ensure `index.html` references a valid entry file.

### Dependencies installed, but dev server does not start

- Check Node version:
  ```bash
  node -v
  ```
- Reinstall dependencies:
  ```bash
  rm -rf node_modules package-lock.json
  npm install
  ```

## Additional documentation

- See `CODE_REVIEW.md` for the detailed technical assessment of the current repository state.
