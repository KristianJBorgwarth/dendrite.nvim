# dendrite.nvim

Neovim client for Dendrite: markdown notes with links, backlinks, tags and templates, indexed
by [dendrite.daemon](https://github.com/KristianJBorgwarth/dendrite.daemon).

## Requirements

| Requirement | Notes |
|---|---|
| Neovim 0.10+ | |
| [dendrite.daemon](https://github.com/KristianJBorgwarth/dendrite.daemon) | The plugin starts and stops it. |
| [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) + [plenary.nvim](https://github.com/nvim-lua/plenary.nvim) | Required, for pickers. |
| [nvim-cmp](https://github.com/hrsh7th/nvim-cmp) | Optional, for slug and tag completion. |

## Install

1. Install the daemon:

   ```sh
   curl -fsSL https://raw.githubusercontent.com/KristianJBorgwarth/dendrite.daemon/master/install.sh | sh
   ```

2. Add the plugin. With [lazy.nvim](https://github.com/folke/lazy.nvim):

   ```lua
   {
     "KristianJBorgwarth/dendrite.nvim",
     dependencies = {
       "nvim-telescope/telescope.nvim",
       "nvim-lua/plenary.nvim",
     },
     config = function()
       require("dendrite").setup({
         vault_name = "notes",
         vault_path = "~/notes",
       })
     end,
   }
   ```

The vault folder must exist. The daemon indexes it on first start.

## Configuration

### One vault

```lua
require("dendrite").setup({
  vault_name = "notes",
  vault_path = "~/notes",
})
```

### Several vaults

Top-level settings apply to every vault. Each vault can override them.

```lua
require("dendrite").setup({
  default_vault = "work",
  templates_dir = "/.templates",
  vaults = {
    work = { path = "~/notes/work" },
    personal = {
      path = "~/notes/personal",
      daily_notes = { dir = "/journal" },
    },
  },
})
```

### Options

Template, daily note and scratch note folders are relative to the vault root.

| Option | Default | Description |
|---|---|---|
| `vault_name` | `"dendrite-vault"` | Vault name, for the one-vault form. |
| `vault_path` | `"~/dendrite-vault"` | Vault folder, for the one-vault form. |
| `vaults` | — | `name = { path = "...", <overrides> }` per vault. Replaces `vault_name` and `vault_path`. |
| `default_vault` | last active vault | Vault to make active on startup. Must be a key in `vaults`. |
| `daemon_path` | `~/.local/bin/dendrite` (Linux), `/usr/local/bin/dendrite` (macOS) | Path to the daemon binary. |
| `templates_dir` | `"/.templates"` | Template folder. |
| `daily_notes.dir` | `"/daily"` | Folder for daily notes. |
| `daily_notes.template_name` | `"daily"` | Template for daily notes. |
| `daily_notes.filename_format` | `"%Y-%m-%d.md"` | Not used yet. Daily notes are always named `YYYY-MM-DD.md`. |
| `scratch_notes.dir` | `"/scratches"` | Folder for scratch notes. |
| `scratch_notes.template_name` | `"scratch"` | Template for scratch notes. |
| `exclude_index_files` | `{}` | Extra directory names the daemon skips when indexing. |
| `override_default_ignores` | `false` | If `true`, `exclude_index_files` replaces the daemon's default ignore list. |

A vault's settings are sent to the daemon only when the vault is first registered. After that
the daemon reads `<vault>/.dendrite/vault.json`, so edit that file to change `templates_dir` or
the ignore settings of an existing vault.

## Commands

| Command | Short | Description |
|---|---|---|
| `:DendriteVault` | `:Dv` | Pick the active vault. |
| `:DendriteVaultCreate` | `:Dvc` | Create a vault. Prompts for a name and a folder (default: the current directory). |
| `:DendriteVaultOpen` | `:Dvo` | Open a folder that has a `.dendrite/vault.json` as a vault. Also repairs a moved vault. |
| `:DendriteBacklinks` | `:Dbl` | Show notes that link to the current note. |
| `:DendriteSearchTags` | `:Dts` | Search notes by tag as you type. |
| `:DendriteRebuild` | `:Drb` | Re-index the active vault. |

## Lua API

```lua
local dendrite = require("dendrite")
```

| Function | Description |
|---|---|
| `setup(opts)` | Starts the daemon and registers vaults, commands and autocommands. |
| `new_note(template_name, dir)` | Prompts for a title, lets you pick a subfolder of `dir`, and creates the note. `template_name = ""` uses the built-in template. |
| `daily_note()` | Opens today's daily note, creating it if needed. |
| `scratch_note()` | Prompts for a title and creates a scratch note. |
| `goto_link()` | Follows the link under the cursor: opens a `[[note]]`, or opens a `[text](url)` in the browser. |
| `vault()` | Returns the active vault's name. |

The plugin sets no keymaps. For example:

```lua
local dendrite = require("dendrite")
vim.keymap.set("n", "<leader>nn", function() dendrite.new_note("", "") end, { desc = "New note" })
vim.keymap.set("n", "<leader>nd", dendrite.daily_note, { desc = "Daily note" })
vim.keymap.set("n", "<leader>ns", dendrite.scratch_note, { desc = "Scratch note" })
vim.keymap.set("n", "gd", dendrite.goto_link, { desc = "Follow link" })
```

## Automatic behaviour

For markdown files inside a vault:

| Event | Action |
|---|---|
| Save | Re-indexes the note and refreshes broken-link warnings. |
| Open | Shows broken-link warnings. |
| Exit Neovim | Stops the daemon. |

Broken links (a `[[slug]]` pointing at a missing note) show as `WARN` diagnostics.

**Deleting, moving or renaming notes:** the plugin doesn't notice these. Run `:DendriteRebuild`
afterwards.

## Completion

With `nvim-cmp` installed, a `dendrite` source is added to markdown buffers.

| You type | Completes |
|---|---|
| `[[` | Note slugs. |
| `"` in a `tags: [...]` line | Tag names. |

## Notes, links and templates

- A note's **slug** is its path relative to the vault, without `.md`: `ideas/hello-world.md`
  has the slug `ideas/hello-world`.
- Link to a note with `[[slug]]` or `[[slug|text]]`.
- The front matter keys `title` and `tags` are indexed. Any other key is stored as custom front
  matter.
- Templates are `.md` files in the templates folder and support `{{title}}`, `{{date}}`,
  `{{slug}}` and `{{file}}`.

The [daemon README](https://github.com/KristianJBorgwarth/dendrite.daemon#note-format) has the full
reference for notes, front matter and templates.
