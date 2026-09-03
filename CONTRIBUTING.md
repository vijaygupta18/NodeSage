# Contributing to NodeSage

Thanks for your interest! NodeSage is a small TypeScript CLI, so getting a
development loop going takes about a minute.

## Development setup

```bash
git clone https://github.com/vijaygupta18/NodeSage.git
cd NodeSage
npm ci            # install exact locked dependencies
npm run build     # tsc -> dist/
npm link          # optional: makes `nodesage` available globally
```

`npm run dev` runs `tsc --watch` so `dist/` is rebuilt as you edit `src/`.

You need [Ollama](https://ollama.com) running locally to exercise the
`train`, `chat` and `fix` commands end to end:

```bash
ollama serve
ollama pull qwen2.5-coder:7b
ollama pull nomic-embed-text
```

## Trying your change

`test-bad-code.js` at the repo root is an intentional fixture: an Express app
full of the problems NodeSage is meant to catch (SQL/command injection,
hardcoded secrets, path traversal, sync I/O on the event loop, unbounded
caches, N+1 queries, missing validation). Use it to sanity-check the fixer:

```bash
nodesage fix ./test-bad-code.js
```

Review the generated diff and answer **no** when prompted so the fixture stays
intact. Please don't "fix" it in a PR — it is supposed to be bad.

## Before opening a pull request

- `npm run build` must pass with no TypeScript errors (CI runs this on
  Node 20 and 22).
- Keep the CLI dependency-light; avoid adding runtime dependencies unless
  they pull their weight.
- Update `README.md` if you add or change a command, flag, or config key.
- Use clear, conventional commit messages (`feat:`, `fix:`, `docs:`, ...).

## Adding a language

Language support lives in `src/languages.ts`: register the file extensions
and the boundary patterns (function/class starts) the chunker should split
on. `src/chunker.ts` uses those patterns to keep chunks aligned to semantic
units. Add an entry to the "Supported Languages" table in `README.md` as
well.

## Reporting bugs

Open an issue with the command you ran, the model(s) configured
(`nodesage config`), your Node and Ollama versions, and the output you saw.
