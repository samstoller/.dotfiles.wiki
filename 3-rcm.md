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
rcm supports a number of configuration variables defined in a an ```.rcrc``` file. Options range from defining the default tags to specifying the dotfile directory location. Some basic examples are:
```bash
## Define multiple dotfile directories
## Dirs listed first take precedence
DOTFILES_DIRS=".dotfiles-more .dotfiles-other .dotfiles"

## Define a specific hostname for machine
## * See note below
HOSTNAME="my-hostname"

## Define tags
TAGS="freebsd development email git laptop gmail"
```

**NOTE:** The ```rcrc``` file is often a good candidate for a host-specific file, since the settings listed in there are often specific to a single machine (like HOSTNAME).

If you didn't catch that above note, it means that the rcm configuration file should be put under dotfile management as well. For example:
```bash
## Register an .rcrc file that contains public settings for all hosts
$ mkrc ~/.rcrc

## Register an .rcrc file for a current host
## Will override public .rcrc file not cascade
$ mkrc -o ~/.rcrc
```

## Other Features
rcm has many features not covered here such as pre and post hooks. Please refer to the rcm project docs and manpages for more.