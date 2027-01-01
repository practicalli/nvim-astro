# Unreleased

# 2027-01-01

## Added

- feat(practicalli): 🔧 key mapping git status for current file
- feat(snippet): update mastodon social link in header snippets
- build(make): 🔧 `deps-update` & `deps-upgrade` tasks
- feat(snippets): 🔧 add Wikipedia W icon

## Changed

- ci(github): 👷 use practicalli zensical custom megalinter flavor
- feat(community): 🔧 switch to `"astrocommunity.git.diffview-plus-nvim"`
- refactor(snippets): ♻️ rename mkdocs name and prefix to zensical
- ci(megalinter): 🔧 change lychee exclude patterns to include zensical config
- feat(template): 🔧 update to AstroNvim 7 from latest template
- feat(practicalli): 🔧 remove visual-multi plugin
- feat(practicalli): 🔧 switch back to neo-tree file explorer default


# 2026-08-05

## Added

- build(make): 🔧 tasks for practicalli projects
- feat(practicalli): ✨ conventional commits plugin
- feat(practicalli): 🔧 key mapping for conventional commits plugin
- ci(github): 👷 latest versions of actions via `make dependencies-update`

| :file                                          | :name                   | :current | :latest |
|------------------------------------------------|-------------------------|----------|---------|
| .github/workflows/changelog-check.yaml         | actions/checkout        | v4       | v7      |
| .github/workflows/megalinter.yaml              | actions/checkout        | v4       | v7      |
|                                                | actions/upload-artifact | v4       | v7.0.1  |
|                                                | oxsecurity/megalinter   | v8       | v9.6.0  |
| .github/workflows/scheduled-stale-check.yaml   | actions/stale           | v9       | v11     |
| .github/workflows/scheduled-version-check.yaml | actions/checkout        | v4       | v7      |


# 2026-04-08

- astronvim: switch to released v6
- practicalli: remove neo-tree, replace with snacks.picker.explorer
- community: add markdown pack including marksman tool
- community: add bash pack to support zsh and bash scripts
- readme: update repo name and overview

# 2026-03-31

Final AstroNvim v5 based version

## Added
- none-ls: use configuration file for markdown lint cli
- clojure: add conjure debug option as comment example

# 2025-07-03

## Added
- community: add rainbow-delimiters with theme support
- community: add color picker ccc-nvim
- community: add emoji completion blink-cmp-emoji
- community: add advanced surround nvim-surround
- community: add search & replace grug-far-nvim
- ftdetect: set *.bb files as clojure filetype #49

## Changed
- practicalli: revert to upstream other.nvim
- practicalli: remove parpar in favor of clojure pack
- dev: ci scheduled stale issue & pr check (monthly)
- practicalli: snacks notifier wrap text

# 2025-04-24

## Added
- readme: describe purpose & use of project
- dev: ci workflows including stylua & stale actions
- dev: git ignore inclusive patterns
- community: neogit plugin rich git client
- community: clojure pack & sub-menu descriptions
- practicalli: personal preferences with conditional skip
- practicalli: startup dashboard logo
- community: proffered plugins from astrocommunity
- colorscheme: load and set catppuccin as theme
- snippets: include vscode snippets from practicalli astro
- practicalli: neovim & plugin preferences, custom key maps
- termux: use locally installed lsp servers
- snippets: comment header & section snippets for lua
- practicalli: toggle between Clojure src and test files
- practicalli: showkeys visualise key presses in neovim
- community: neovide GUI recipe from Astrocommunity
- snippets: neovim api examples in lua from folke/dots
- practicalli: git related key mappings (neogit, gist-nvim)
- ftplugin: parinfer toggle key map for clojure
- practicalli: notifier log level WARN
- practicalli: buffer tab navigation key mappings

## Changed
- lazy: enable zipPlugin to view src inside jar files
- community: picker-lsp-mappings recipe replaces custom code
- practicalli: disable snacks indent guides by default
- community: remove gitlinker-nvim (replaced by snack gitbrowse)
- practicalli: configure showkeys for lazy loading
- practicalli: configure trim for lazy loading
- practicalli: configure other for lazy loading
- practicalli: disable default_mappings in better-escape (#32)
- config: remove unused files from astronvim template
- practicalli: use other-nvim from astrocommunity
- practicalli: rename user-practicalli.lua to practicalli.lua
- practicalli: use other.nvim from practicalli fork (until pr merged)
- community: include parpar.nvim until Astrocommunity Clojure pack updated
- practicalli: vertical split for other-nvim `,tS` key map
- practicalli: fix troubleshoot options for conjure
- community: remove parpar-nvim in favour of clojure pack
