## Setting Up A New Host
Installing to a new host is a simple task:
```bash
$ cd ~

## Clone your repos
$ git clone git@github.com:<username>/.dotfiles.git
$ git clone git@github.com:<username>/.dotfiles-private.git

## Move (or delete) any configuration files that are in the repo
$ rm .vimrc .screenrc ~/.dotfiles-old/

## Install the global rcrc file first
## Then create the symlinks
$ rcup -v rcrc
$ rcup -v
```
It's probably better that you move the existing files to a temporary directory instead of deleting them. rcm will not symlink files that already exist which is a good and safe thing to do by default. It also allows us to keep the current hosts' configuration files and only install new ones on an ```rcup```. It basically prevents accidental overwrites.

The only tricky part here is the final two ```rcup``` commands. The reason we pull in the rcrc file first is so that we have the dotfile directory locations. Remember that by default, rcm sources from ~/.dotfiles and that we are storing our definitions in the config file. If we didn't install rcrc first, rcup would only install from the core directory.

## Updating A Host
Updating a host is even easier. Simply pull down the latest changes and run ```rcup```:
```bash
$ cd ~/.dotfiles
$ git pull
$ cd ~/.dotfiles-private
$ git pull
$ cd ~
$ rcup -v
```