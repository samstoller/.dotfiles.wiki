
## rcm Basics
Now that we have rcm installed, let's talk about the basics:
>_rcm is a command-line suite of UNIX tools designed to managed your dotfiles in one or more repositories._

In other words, rcm is used to track and manage your dotfiles, much like a package manger. There are four commands in the rcm suite:
```bash
$ lsrc    # List blessed files
$ mkrc    # Register (bless) a file
$ rcup    # Symlink all (or specified) files
$ rcdn    # Remove a symlinked file
```
You first register (or bless) files into the manager:
```bash
$ cd ~
$ mkrc .bashrc .vimrc .gitconfig
$ lsrc
```
Once registered with rcm, you can batch apply commands to the group of files, like creating all of the symlinks back to the homedir:
```bash
$ rcup -v   # Make links and echo details
```
And that's it for now since to start you won't need to do much more than register your files and make the symlinks. You can find more information about the project on the [rcm github](https://github.com/thoughtbot/rcm) page. For command help, rcm comes installed with several detailed man pages:
```bash
## While rcm is not itself a command, the man page contains
## very detailed help, including a Quick Start and FAQ
$ man rcm

## Command reference
$ man [lsrc|mkrc|rcup|rcdn]
```

## rcm Features


## rcm Configuration