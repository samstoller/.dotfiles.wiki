## Init the repos
Go ahead and login to your primary host, cd to the working area and init the dotfile repos. You can either clone from bare repos or you can create your own directories, define the remote origin and push. For this tutorial we are assuming you have working knowledge of git and will handle the implementation and management of the repos however you see fit:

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
It's now time to decide which files to manage and put into the dotfiles system. Take a look at the available files, view them if necessary to determine if they have sensitive information and then bless them into the appropriate repository.

rcm does not yet support dotfiles that don't begin with a dot, so files that can be included are:
* Any ```*rc``` files that begin with a dot
* Any other configuration files that begin with a dot

```bash
## Gaze upon your awesome dotfiles
$ ls -a

## Bless files the public repo (.dotfiles)
$ mkrc .bashrc .vimrc .screenrc .gitconfig

## Bless files into the private repo (.dotfiles-private)
$ mkrc -d .dotfiles-private/ .privaterc

## Bless files into the
$ mkrc -o .rcrc
$ mkrc -B my-hostname .rcrc
```
