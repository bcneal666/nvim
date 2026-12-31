# Design Rules

## Surfaces

- Theme: Cyberdream (`cyberdream.nvim`), `transparent = false`. <!-- 2026-12-31: observed from lua/plugins/colorschema.lua -->

## Color

- Foreground `#00ff00`: palette `fg`, `Normal`, `@markup`, `@text`, `@markup.raw`. <!-- 2026-12-31: observed from lua/plugins/colorschema.lua -->
- Terminal colors follow the theme (`terminal_colors = true`). <!-- 2026-12-31: observed from lua/plugins/colorschema.lua -->
- Color values preview as background swatches, Tailwind classes included. <!-- 2026-12-31: observed from lua/plugins/css.lua -->

## Typography

- Comments are italic (`italic_comments = true`). <!-- 2026-12-31: observed from lua/plugins/colorschema.lua -->

## Spacing & layout

- Lines wrap at word boundaries (`wrap`, `linebreak`). <!-- 2026-12-31: observed from lua/config/options.lua -->
- `conceallevel = 0`: markup syntax stays visible. <!-- 2026-12-31: observed from lua/config/options.lua -->

## Interaction

- Completion popup opens while typing; no preselect, no auto insert. <!-- 2026-12-31: observed from lua/plugins/blink.lua -->
