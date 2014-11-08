## Init the repos
Go ahead and login to your primary host, cd to the working area and init the dotfile repos. You can either clone from bare repos or you can create new local directories and define the remote origin and push at a later time. For this tutorial we are assuming you have working knowledge of git and will handle the implementation and management of the repos however you see fit:

```bash
## Clone your bare repos
$ git clone git@github.com:<username>/.dotfiles.git
$ git clone git@github.com:<username>/.dotfiles-private.git

# OR

## Mkdir an area for your files and set origin/git push later
$ mkdir ~/.dotfiles ~/.dotfiles-private
$ git init
$ ...
```
## Bless the dotfiles
rcm does not yet support dotfiles that don't begin with a dot, so the only files that can be included are:
* Any ```*rc``` files that begin with a dot
* Any other configuration files that begin with a dot

It's now time to decide which files to manage and put into the dotfiles system. Take a look at the available files, view them if necessary to determine their content and then bless them into the appropriate repository. Remember to look for private and host-specific files and information and use the appropriate flags:
* -d DIR
* -B HOST
* -t TAG
```bash

For example:
## Gaze upon your awesome dotfiles
$ ls -a
$ less .gitconfig

## Bless files to the public repo (.dotfiles)
$ mkrc .bashrc .vimrc .screenrc .gitconfig

## Bless files to the private repo (.dotfiles-private)
$ mkrc -d .dotfiles-private/ .privaterc

## Bless files to the private repo for the current host
$ mkrc -d .dotfiles-private/ -o .my.cnf

## Bless files to the public repo for a specific host
$ mkrc -B my-custom-host .rcrc
```
