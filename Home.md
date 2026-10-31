# Documentation

- [Getting Started](getting-started) — clone, install, build, test, and run the CLI locally.
- [Architecture](architecture) — the package graph, build pipeline, config system, and CLI, for developers.
- [Contributing](CONTRIBUTING) — code conventions, the validation gate, and how to open a pull request.
- [Code of Conduct](CODE_OF_CONDUCT)
- [Security Policy](SECURITY) — how to report a vulnerability.

## Packages

Each package and toolkit has its own README with install/usage/API detail:

| Package                                       | What it does                                                                  |
| --------------------------------------------- | ----------------------------------------------------------------------------- |
| [`@minimaz/core`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/core)           | Filesystem utilities shared across the ecosystem.                             |
| [`@minimaz/logger`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/logger)       | Minimal, performance-oriented structured logger, plus shared CLI error handling (`KnownError`, `handleCliError`). |
| [`@minimaz/markdown`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/markdown)   | Dependency-free Markdown parser with HTML/PDF renderers.                      |
| [`@minimaz/css`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/css)             | Dependency-free CSS minifier and `@import` bundler.                           |
| [`@minimaz/js`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/js)               | Dependency-free JavaScript minifier.                                          |
| [`@minimaz/ts`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/ts)               | TypeScript/TSX transpiler via the `typescript` compiler.                      |
| [`@minimaz/json`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/json)           | Dependency-free JSON parse/minify/format.                                     |
| [`@minimaz/validate`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/validate)   | Structural validators for CSS, HTML, JS, TS, and JSON.                        |
| [`@minimaz/html`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/html)           | HTML minifier, plus `@minimaz/validate`'s HTML validator re-exported.         |
| [`@minimaz/config`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/config)       | Loads and validates `minimaz.config.json`.                                    |
| [`@minimaz/templates`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/templates) | Manages the global `~/.minimaz` directory and template CRUD.                  |
| [`@minimaz/bundler`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/bundler)     | Zero-dependency relative-import JS/TS module graph resolver. Used by `@minimaz/cli`'s `build` command. |
| [`@minimaz/local-server`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/local-server) | Dependency-free `node:http` static file server with SSE live reload, for serving a built site during development. Wired into `@minimaz/cli`'s `serve` command. |
| [`@minimaz/cli`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/packages/cli)             | Library implementing the `minimaz`/`mz` commands — `help`, `version`, `validate`, `init`, `config`, `template`, `docs`, `clear`, `build`, `serve`. |
| [`@minimaz/sitekit`](https://github.com/zellerindustries/minimaz-monorepo/tree/main/toolkits/sitekit)     | The published `minimaz`/`mz` binary, wrapping `@minimaz/cli`'s commands.      |

Project status and the `minimaz-cli` migration checklist are internal working ledgers, not published docs — see
`.claude/status.md` and `.claude/migration.md`.
