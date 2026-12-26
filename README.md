# nakokit

An interactive starter generator for full-stack Nako-style web, desktop, and Android apps. Run one command to scaffold a dark-themed React + Bun app with end-to-end typed APIs, optional SQLite or Postgres, and optional desktop and Android shells, ready to ship.

## Why nakokit

- **Consistent Nako look out of the box.** Comes pre-wired with [nakomponents](https://github.com/QuillDev/nakomponents) and the near-black + pink theme.
- **End-to-end type safety.** Shared typed client/server routes and schema validation with zero boilerplate.
- **Pick only what you need.** Toggle SQLite, Postgres, Electron desktop, and Kotlin Android shells interactively or with CLI flags.
- **One check command.** Ships with linting, typechecking, tests, and build verification wired up from the start.

## Usage

```bash
bunx github:QuillDev/nakokit
```

Or pass flags directly:

```bash
bunx github:QuillDev/nakokit my-app --yes
bunx github:QuillDev/nakokit my-app --yes --db postgres --no-android --no-desktop
```
