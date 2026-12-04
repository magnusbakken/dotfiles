# Dotfiles

My personal configuration for various Linux tools, for use with GNU Stow.

## Overview

These are my current dotfiles:

- `desktop`: Some desktop settings for Linux
- `fzf`: Fuzzy Finder settings
- `git`: Configuration for git
- `kitty`: Kitty terminal settings
- `shell`: `.profile` settings (I use zsh as my shell)
- `tmux`: Terminal Multiplexer settings
- `tmux-service`: Some startup settings for tmux
- `zsh`: Z Shell settings

## Machine-specific customization

Some of the files allow separate hooks for machine-specific settings:

- `~/.config/shell/local.env` for `.profile` and `.zshenv`
- `~/.config/shell/local.zsh` for `.zshrc`
- `~/.config/git/local` for git

## Installation with Stow

From this checkout, preview application of the packages:

    stow --dir="$PWD" --target="$HOME" --no-folding --simulate --verbose fzf git kitty shell tmux tmux-service zsh

To apply everything:

    stow --dir="$PWD" --target="$HOME" --no-folding fzf git kitty shell tmux tmux-service zsh

## Claude settings

There are some Claude hooks that add tmux Claude status indicators and,
another one that blocks commands explicitly targeting `.env` files.

Some settings need to be merged from ~/.config/tmux/claude-hooks.json into
the ~/.claude/settings.json. The merge can be done with this command:

    tmp="$(mktemp)" && jq -s '.[0] * {hooks: ((.[0].hooks // {}) + (.[1].hooks // {}))}' ~/.claude/settings.json ~/.config/tmux/claude-hooks.json > "$tmp" && mv "$tmp" ~/.claude/settings.json

Active and inactive Catppuccin window tabs show bold `⟳` (working),
`⏸` (waiting), or `✔` (done) beside the window name, using the theme's sky,
yellow, and green colors. The background color of the tab also changes.

## Per-clone Git setup

I've set up git commit and push hooks to ensure that I only use my private
GitHub account when working from a device associated with a work account.

To make git use the `.githooks` folder as its source of hooks:

    git config core.hooksPath .githooks

If you want to reuse this repo and use the hooks, replace the email address in
`.githooks/identity-check.py` with your own.
