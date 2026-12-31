# REVIEW.md

## Checks

No CI workflows or automated tests in the repo.

| Check            | Command                                                   | Config               |
| ---------------- | --------------------------------------------------------- | -------------------- |
| Lua (Linux)      | `~/.local/share/nvim/mason/bin/stylua --check lua/`       | `stylua.toml`        |
| Markdown (Linux) | `~/.local/share/nvim/mason/bin/markdownlint-cli2 <files>` | `.markdownlint.json` |

## Generated and vendored paths

- Generated: `lazy-lock.json` (written by `:Lazy update` / `:Lazy sync`), `lazyvim.json` (written by `:LazyExtras`).
- Installed from upstream, source and hash pinned in `skills-lock.json`: `.claude/skills/`, `.agents/skills/`.
