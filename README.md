# Neovim Configuration

> This repository is a fork of [tonybanters/nvim](https://github.com/tonybanters/nvim), customized for my personal workflow.

**Leader key:** `<Space>`

---

## General Keybinds

Defined in `lua/config/keybinds.lua`.

| Mode     | Key          | Action                                                                   |
|----------|--------------|--------------------------------------------------------------------------|
| `n`      | `<leader>pv` | Open netrw file explorer (`:Ex`)                                         |
| `n`      | `J`          | Join lines while keeping the cursor in place                             |
| `n`      | `<C-d>`      | Scroll half-page down and center cursor                                  |
| `n`      | `<C-u>`      | Scroll half-page up and center cursor                                    |
| `n`      | `n`          | Jump to next search match and center cursor                              |
| `n`      | `N`          | Jump to previous search match and center cursor                          |
| `n`      | `Q`          | Disabled (no-op for Ex mode)                                             |
| `i`      | `jj`         | Exit insert mode (`<Esc>`)                                               |
| `n`      | `<leader>s`  | Search and replace word under cursor on the current line                 |
| `n`      | `<leader>x`  | Make current file executable (`chmod +x`)                                |
| `n`, `v` | `<leader>d`  | Delete into the black-hole register (without overwriting clipboard)      |
| `n`, `v` | `<leader>y`  | Yank into system clipboard via OSC52 (`vim-oscyank`, works over SSH)     |
| `n`      | `<leader>rl` | Reload Neovim config (`~/.config/nvim/init.lua`)                         |
| `n`      | `<leader>u`  | Toggle Undotree                                                          |
| `n`      | `<leader>so` | Source the current file (`:so`)                                          |

---

## Visual Mode & Text Objects

Defined in `lua/config/keybinds.lua` and `plugin/tonysitter.lua`.

| Mode     | Key          | Action                                                  |
|----------|--------------|---------------------------------------------------------|
| `v`      | `J`          | Move selected lines down and re-indent                  |
| `v`      | `K`          | Move selected lines up and re-indent                    |
| `x`      | `<leader>p`  | Paste over selection without overwriting clipboard      |
| `x`, `o` | `af`         | Select around function (Treesitter text object)         |
| `x`, `o` | `if`         | Select inside function (Treesitter text object)         |

---

## Telescope

Defined in `after/plugin/telescope.lua`.

| Mode | Key          | Action                                                              |
|------|--------------|---------------------------------------------------------------------|
| `n`  | `<leader>ff` | Find files                                                          |
| `n`  | `<leader>fo` | Open recently opened files (`oldfiles`)                             |
| `n`  | `<leader>fq` | Open quickfix list                                                  |
| `n`  | `<leader>fh` | Search Neovim help tags                                             |
| `n`  | `<leader>fm` | Search man pages (all sections)                                     |
| `n`  | `<leader>fb` | List open buffers                                                   |
| `n`  | `<leader>fg` | Prompt for a string and grep across project                         |
| `n`  | `<leader>fc` | Grep occurrences of the current file's name (without extension)     |
| `n`  | `<leader>fs` | Grep for the word under the cursor                                  |
| `n`  | `<leader>fi` | Find files in Neovim config directory (`~/.config/nvim/`)           |

**Inside Telescope prompt (insert mode):**

| Mode | Key     | Action                                              |
|------|---------|-----------------------------------------------------|
| `i`  | `<C-k>` | Move to previous result                             |
| `i`  | `<C-j>` | Move to next result                                 |
| `i`  | `<C-q>` | Send selected/all results to quickfix list and open |

---

## Harpoon

Defined in `after/plugin/harpoon.lua`.

| Mode | Key          | Action                                       |
|------|--------------|----------------------------------------------|
| `n`  | `<leader>a`  | Add current file to Harpoon list             |
| `n`  | `<C-e>`      | Toggle Harpoon quick menu                    |
| `n`  | `<C-p>`      | Jump to previous Harpoon mark                |
| `n`  | `<C-n>`      | Jump to next Harpoon mark                    |
| `n`  | `<leader>fl` | Open Harpoon working list in Telescope       |

---

## Completion (`nvim-cmp`)

Defined in `after/plugin/completion.lua`.

| Mode     | Key         | Action                                                   |
|----------|-------------|----------------------------------------------------------|
| `i`      | `<CR>`      | Confirm selected completion item                         |
| `i`      | `<C-e>`     | Abort completion menu                                    |
| `i`      | `<C-Space>` | Manually trigger completion menu                         |
| `i`      | `<C-n>`     | Select next completion item                              |
| `i`      | `<C-p>`     | Select previous completion item                          |
| `i`      | `<C-f>`     | Scroll completion documentation down                     |
| `i`      | `<C-u>`     | Scroll completion documentation up                       |
| `i`, `s` | `<Tab>`     | Select next completion item (or fallback to `<Tab>`)     |
| `i`, `s` | `<S-Tab>`   | Select previous completion item                          |

---

## LSP

Defined in `plugin/lsp.lua` (buffer-local, active when an LSP attaches).

| Mode     | Key    | Action                                                                           |
|----------|--------|----------------------------------------------------------------------------------|
| `n`      | `K`    | Show hover documentation                                                         |
| `n`      | `gd`   | Go to definition *(for `phpls` views, also resolves variables from `/controllers`)* |
| `n`      | `gD`   | Go to declaration                                                                |
| `n`      | `gi`   | Go to implementation                                                             |
| `n`      | `go`   | Go to type definition                                                            |
| `n`      | `gr`   | Show references *(for `phpls` views, also searches `/controllers` and `/views`)* |
| `n`      | `gs`   | Show signature help                                                              |
| `n`      | `gl`   | Show diagnostics in a floating window                                            |
| `n`      | `<F2>` | Rename symbol                                                                    |
| `n`, `x` | `<F3>` | Format buffer/selection asynchronously                                           |
| `n`      | `<F4>` | Show code actions                                                                |

---

## Floating Terminal

Defined in `plugin/flterm.lua`.

| Mode | Key          | Action                                    |
|------|--------------|-------------------------------------------|
| `n`  | `<leader>ft` | Toggle floating terminal (`:Flterm`)      |
| `t`  | `<Esc><Esc>` | Exit terminal mode (`<C-\><C-n>`)         |

---

## Sticky Context Header

Defined in `plugin/tonycontext.lua`.

| Mode | Key          | Action                      |
|------|--------------|-----------------------------|
| `n`  | `<leader>th` | Hide sticky context header  |
| `n`  | `<leader>tu` | Unhide sticky context header|

---

## Utilities

Defined in `plugin/docgen.lua` and `plugin/quickformat.lua`.

| Mode | Key          | Action                                                                    |
|------|--------------|---------------------------------------------------------------------------|
| `n`  | `<leader>dg` | Generate doc comment for function on current line (C/C++, Go, Rust, Python) |
| `n`  | `<leader>qq` | Reformat comma-separated content inside parentheses onto multiple lines   |

---

## LSP Servers

LSP servers are configured natively in `plugin/lsp.lua` via `vim.lsp.config` and `vim.lsp.enable` (no Mason required—install whichever servers you need via your system package manager or language toolchain):

- **Lua:** `lua-language-server` (`luals`)
- **CSS / SCSS / Less:** `vscode-css-language-server` (`cssls`)
- **JSON / JSONC:** `vscode-json-languageserver` (`jsonls`)
- **PHP:** `intelephense` (`phpls`)
- **JavaScript / TypeScript:** `typescript-language-server` (`ts_ls`)
- **Python:** `basedpyright-langserver` (`basedpyright`), `ruff` (`ruff`)
- **C / C++:** `clangd`
- **Rust:** `rust-analyzer` (`rust_analyzer`)
- **Go / Templ:** `gopls`, `templ`
- **Zig:** `zls`
- **Odin:** `ols`
- **C3:** `c3lsp`
- **D:** `serve-d` (`serve_d`)
- **Nix:** `nixd`
- **Haskell:** `haskell-language-server-wrapper` (`hls`)
- **Racket / Scheme:** `racket-langserver` (`racket_langserver`)
- **Markdown:** `marksman`
- **SQL:** `sqls`
