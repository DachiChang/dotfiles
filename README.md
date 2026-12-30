# dotfiles

## Install

1. clone dotfiles to ~/
2. install packages, stow included (brew bundle --file=~/dotfiles/brew/.Brewfile)
3. cd dotfiles
  - stow brew
  - stow zsh
  - stow nvim
  - stow tmux
  - stow misc
  - stow alacritty
  - stow htop
  - stow k9s
  - stow opencode
  - stow agents

## Uninstall

1. cd dotfiles
  - stow -D brew
  - stow -D zsh
  - stow -D nvim
  - stow -D tmux
  - stow -D misc
  - stow -D alacritty
  - stow -D htop
  - stow -D k9s
  - stow -D opencode
  - stow -D agents

## Agents

### skills

Reference
  - https://github.com/vercel-labs/skills

Command
  - npx skills update -g -y

## Brew

Edit ~/.Brewfile first, then sync

Command
  - brew bundle check -g --no-upgrade
  - brew bundle -g --no-upgrade
  - brew bundle cleanup -g --formula --cask --zap
  - brew upgrade NAME
  - brew upgrade --formula

## NeoVim

 - [Releases · neovim/neovim](https://github.com/neovim/neovim/releases)
 - Install dependency
    - golang
    - unzip
    - npm
    - python3
    - ripgrep

Command
  - Lazy
  - Mason
  - TSUpdate
  - checkhealth

## Vim

Reference
  - https://blog.chh.tw/posts/vim-vundle/
  - http://terrychen.logdown.com/posts/2014/10/05/vundle-installation

Command
  - PluginInstall
  - PluginClean
  - PluginList

## Tmux

KeyBind
  - F11 previous window
  - F12 next window

PluginManager
  - prefix + I, to install plugins
  - prefix + U, to update plugins
  - prefix + alt + u, to clean plugins

SessionManagement
  - prefix + ctrl + s, to save session environment
  - prefix + ctrl + r, to restore session environment

## Screen

KeyBind
  - F11 previous screen
  - F12 next screen

## Tcsh

## Misc

### editrc

Reference
 - https://dev.mysql.com/doc/refman/5.6/en/mysql-tips.html
