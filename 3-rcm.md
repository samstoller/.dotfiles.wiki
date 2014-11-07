>_rcm is a command-line suite of UNIX tools designed to managed your dotfiles in one or more repositories._

Simply put, rcm is used to track and manage your dotfiles, much like a package manger. You can find more information about the project on the [rcm github](https://github.com/thoughtbot/rcm) page. For command help, rcm comes installed with several detailed man pages:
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
## Useful Features


## Configuration