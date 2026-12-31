# Product

This is a personal Neovim configuration built on LazyVim. It is synced between Windows workstations and Linux VPS machines with `git push` and `git pull`.

## Features

- blink.cmp provides the completion popup, including LSP candidates and Tailwind classes.
- The Cyberdream theme is used with a bright green foreground.
- fzf-lua handles searching and snacks.explorer handles file browsing.
- A web language stack is enabled through LazyVim extras, including TypeScript, Tailwind, JSON, YAML, Markdown, SQL, TOML and Solidity.
- Memory and concurrency limits adapt to the number of CPU cores.
- SSH sessions and headless herdr terminals use OSC 52 so that yanked text reaches the local clipboard.

## Entry points

- `init.lua` loads `lua/config/lazy.lua`, which loads the LazyVim plugins and then the specs in `lua/plugins/`.
