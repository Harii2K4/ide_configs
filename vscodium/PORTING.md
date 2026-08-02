# Neovim to VSCodium port

This directory is a non-destructive port of `my_nvim_config` for VSCodium or
another VS Code fork using the Open VSX `vscodevim.vim` extension.

## Files

- `settings.json` contains editor behavior and VSCodeVim mappings.
- `keybindings.json` contains terminal, task, and multicursor shortcuts.
- `extensions.json` lists recommended Open VSX extensions.
- `tasks.json` contains tmux-sessionizer, Python REPL, and LazyGit tasks.

## Installation

1. Install **Vim** (`vscodevim.vim`) from Open VSX.
2. Install the wanted entries from `extensions.json`. Only VSCodeVim is required;
   the others supply language servers, formatters, Supermaven, and Tokyo Night.
3. Merge this directory's `settings.json` into VSCodium's user
   `settings.json`.
4. Merge the entries from `keybindings.json` into VSCodium's user
   `keybindings.json`.
5. Copy `tasks.json` to `.vscode/tasks.json` inside projects where the tmux,
   Python, and LazyGit tasks should be available.

On Linux, VSCodium normally keeps its user configuration in:

```text
~/.config/VSCodium/User/
```

Other VS Code forks use their own user configuration directory. Merge existing
files instead of replacing them wholesale.

## Ported behavior

| Neovim area | VSCodium equivalent |
| --- | --- |
| Vim motions and leader | VSCodeVim with Space as leader |
| Relative numbers, four-space tabs, no wrapping, 88-column ruler | Native editor settings |
| JetBrains Mono | Editor and integrated terminal font family |
| Clipboard and black-hole register mappings | VSCodeVim register mappings |
| Stable `J`, visual line movement, persistent visual indentation | VSCodeVim and editor actions |
| Telescope | Quick Open, workspace symbols, and Search |
| Oil | Explorer on `Space p v` |
| LSP mappings | Definition, hover, symbols, actions, references, rename, and parameter hints |
| Trouble | Problems and Outline views with diagnostic navigation |
| nvim-cmp and LuaSnip | Native suggestions and snippet placeholders |
| Treesitter, statusline, and notifications | Native language and workbench UI |
| Conform | Ruff and Prettier formatting/fixes on save |
| Autopairs and autotag | Native language-aware pairs and linked tag editing |
| mini.surround | VSCodeVim surround with `sa`, `sd`, and `sr` aliases |
| mini.operators register replacement | VSCodeVim's `gr` emulation |
| vim-visual-multi | Native next-match and vertical multicursors |
| Harpoon | Pinned tabs, editor picker, and editor positions 1–4 |
| Fugitive and LazyGit | Source Control view plus a LazyGit task |
| git-conflict | Leader-based current, incoming, and both actions |
| mini.diff | Previous/next change and current-file diff |
| Markview | Built-in Markdown preview and side preview |
| Undotree | Persistent hot-exit undo and Timeline |
| Floating terminal | Integrated terminal on `Alt-T`; `Esc Esc` returns to the editor |
| Theme picker | Tokyo Night and the native theme selector |
| External commands | tmux-sessionizer on `Alt-F` and Python REPL on `Alt-X` |

`vim.useSystemClipboard` remains disabled, matching Neovim's normal register
behavior. `Space y` and `Space Y` explicitly use the system clipboard, while
`Space d` uses the black-hole register.

## Intentional differences

- `Space s` opens the current-file replace UI. VS Code cannot reproduce the
  exact prefilled Vim substitution command.
- `Space p w s` and `Space p W s` both open workspace Search. The Search view's
  **files to include** field replaces Telescope multi-grep's glob syntax.
- `Space f f` keeps respecting ignore files. Ignore behavior was not disabled
  globally because that would make normal file searches noisy.
- Trouble's current-buffer and severity-only variants converge on the Problems
  view because its filters are UI state rather than stable command arguments.
- Harpoon slots correspond to editor tab positions instead of a separate,
  persistent four-file list. Pinning tabs helps keep their order stable.
- `Space u` focuses Timeline where available; VS Code has no visual branching
  undo tree.
- Conflict actions use leader prefixes so normal Vim `c` operator sequences are
  not stolen. Bare `co`, `ct`, `cb`, `c0`, `[c`, and `]c` were not mapped.
- mini.diff hunk text objects and apply/reset operators, mini.operators exchange,
  surround find/highlight, generic Neogen generation, Cellular Automaton, and
  VimBeGood have no close built-in equivalents.
- Supermaven can provide inline completion, but VS Code settings cannot reproduce
  the Neovim callback that dynamically blocks suggestions for gitignored and
  secret-like files. Review its privacy and exclusion settings before enabling
  it.
- Transparent workbench styling was omitted because it requires unsupported
  custom-CSS modification.

The task bindings expect `tmux`, `tmux-sessionizer`, `python`, and optionally
/001 󰘦  settings.json
`lazygit` to be available on the task environment's `PATH`. JetBrains Mono must
also be installed on the system for the configured editor and terminal font to
take effect.
