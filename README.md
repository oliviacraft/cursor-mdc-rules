# cursor-mdc-rules

50 production-tested `.mdc` rules for Cursor agent mode — across 14 stacks.

> **Why .mdc?** Cursor agent mode reads `.cursor/rules/*.mdc` — not `.cursorrules`. If your rules are in `.cursorrules`, agent mode ignores them silently. These files use the correct format.

## Quick start

1. Copy the `.mdc` file for your stack into `.cursor/rules/`
2. Done. Cursor agent mode picks them up automatically.

## Free samples (this repo)

| File | Stack |
|---|---|
| [react-nextjs.mdc](rules/react-nextjs.mdc) | React + Next.js App Router |
| [typescript.mdc](rules/typescript.mdc) | TypeScript strict mode |
| [python.mdc](rules/python.mdc) | Python / FastAPI / Django |
| [go.mdc](rules/go.mdc) | Go |
| [api-errors.mdc](rules/api-errors.mdc) | API error handling |
| [no-any.mdc](rules/no-any.mdc) | TypeScript no-any enforcement |

## Full pack — 50 rules, 14 stacks

**[Cursor Rules Pack — $27](https://oliviacraftlat.gumroad.com/l/wyaeil)**

Includes: React, Next.js, TypeScript, Python, Go, Rust, Vue.js, Swift, Ruby on Rails, Kubernetes, Docker, Deno, and more.

Each file: correct `.mdc` frontmatter, glob scoping, `alwaysApply: true`. Instant download.

## Migration from .cursorrules

See the [migration guide](https://gist.github.com/oliviacraft/1d3766e2572f7ce164ed87db49cf66b9) — how to convert existing `.cursorrules` files to `.mdc` format.

## Also for Claude Code

If you use Claude Code, check the **[CLAUDE.md Rules Pack](https://oliviacraftlat.gumroad.com/l/skdgt)** — 13 rules per stack that load automatically every session.

---
Made by [OliviaCraft](https://oliviacraft.lat)
