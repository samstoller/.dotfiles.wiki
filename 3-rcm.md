>_rcm is a command-line suite of UNIX tools designed to managed your dotfiles in one or more repositories._

Simply put, rcm is used to track and manage your dotfiles, much like a package manger. You can find more information about the project on the [rcm github project home](https://github.com/thoughtbot/rcm). For command help, rcm comes installed with several detailed man pages:
```bash
## While rcm is not itself a command, the man page contains
## very detailed help, including a Quick Start and FAQ
$ man rcm

## Command reference
$ man [lsrc|mkrc|rcup|rcdn]
```
## Basics
There are four commands in the rcm suite:
```bash
$ lsrc    # List blessed files
$ mkrc    # Register (bless) a file
$ rcup    # Symlink all (or specified) files
$ rcdn    # Remove a symlinked file
```
The most basic use of rcm is to use it to batch symlink the dotfiles from the repository directory to your homedir.

First, you register (or bless) files into the manager:
```bash
$ mkrc ~/.bashrc ~/.vimrc ~/.gitconfig
```
Once registered, run one command to symlink all the files:
```bash
$ rcup -v   # -v echos link details
```
To view a list of all registered files:
```bash
$ lsrc
$ lsrc -vvv   # Really verbose
```
## Blessing Files
By default, with no arguments, rcup will bless files into the ~/.dotfiles directory. However, mkrc supports many useful options:
```bash
## Bless file to a specific directory
$ mkrc -d ~/.dotfiles-other .vimrc

## Bless file to multiple directories
$ mkrc -d ~/.dotfiles-other -d ~/.dotfiles-special .vimrc

## Bless file and tag it with 'work'
$ mkrc -t work .vimrc

## Bless a host-specific file
$ mkrc -o .vimrc               # -o = $HOSTNAME
$ mkrc -B my-hostname .vimrc   # -B = custom hostname, implies -o

## Combine any of the above flags
$ mkrc -d ~/.dotfiles-other -t 'editors' -o .vimrc
```
By using the tagging and host features of rcm, you can create highly customized dotfile configurations for each one of your machines. These are the main features we will be using to configure our dotfiles a bit later.

## Configuration

## Other Features
rcm has many features not covered here such as pre and post hooks. Please refer to the rcm project docs and manpages for more.