# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository actually is

Despite the name `live-crypto-rsi-bot`, **this repository currently contains no actual source code**. The entire working tree is a single commit ("Add initial project files for setup") that adds one file, `code`, whose contents are just a plain-text list of filenames:

```
index.html
package.json
vite.config.js
.gitignore
src/main.jsx
src/App.jsx
```

None of those listed files exist in the repo — `code` is a text note, not a script or manifest. There is no README, no `package.json`, no `src/` directory, no build config, and no application logic of any kind. There is nothing here that implements RSI signals, connects to a crypto exchange, or runs a bot.

**Do not assume this is a working trading bot.** Before doing any feature work, check with the user whether the intent is to (a) scaffold the project fresh, matching the filenames hinted at in `code` (which imply a Vite + React app), or (b) something else entirely — the filenames are the only hint of intended direction, not a confirmed spec.

## Tech stack

Unconfirmed / not yet implemented. The filenames in `code` (`vite.config.js`, `src/main.jsx`, `src/App.jsx`, `index.html`) suggest an intended **Vite + React** frontend project, but no `package.json` or dependency manifest exists to confirm framework versions, package manager, or any RSI/exchange libraries.

## Install / run

There is currently no install or run command that works:

### Known issues
- `npm install` fails immediately because no `package.json` exists:
  ```
  npm error code ENOENT
  npm error path /workspace/live-crypto-rsi-bot/package.json
  npm error enoent Could not read package.json: Error: ENOENT: no such file or directory
  ```
  (Verified by actually running `npm install` in the repo root.)
- There is no `requirements.txt`, `pyproject.toml`, `Cargo.toml`, or other manifest either — this is not a partially-broken install, there is simply no project scaffold yet.

To make this project runnable, someone needs to actually scaffold it (e.g. `npm create vite@latest . -- --template react`) and commit the real files, not just a text list of filenames.

## Exchange / API integration

None. There is no code, so there are no exchange clients, API calls, or env var usage to document. No `.env`, `.env.example`, or config files exist in the repo.

## Configuration required to run

None currently applicable — there is nothing to configure because there is nothing to run. Once real code is added, revisit this section to document required exchange API keys/secrets and how they should be supplied (e.g. via a gitignored `.env`), matching whatever exchange client is actually integrated.

## Security note

No credentials, API keys, or secrets are present anywhere in this repository's history (single commit, single text file) — confirmed by inspecting the full git history and working tree.
