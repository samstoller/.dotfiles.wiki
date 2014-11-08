## Choose a host
When you are configuring your dotfiles for the first time, you will be doing most of the work up-front and then you can login to the rest of your hosts and clone the project easily. So it makes sense to choose the host you use most frequently or the one with the most accurate and up-to-date dotfiles.

## Init the repos
First, as a word of caution, I would backup my existing dotfiles. You can always delete the backups once you have properly tested your dotfile setup and committed your changes.

Next, go to the working area (your homedir) and init the dotfile repos. You can either clone from bare repos or you can create new local directories, define the remote origin and push at a later time. For this tutorial we are assuming you have working knowledge of git and will handle the implementation and management of the repos however you see fit:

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
$ mkrc -d ~/.dotfiles-private/ .privaterc

## Bless files to the private repo for the current host
$ mkrc -d ~/.dotfiles-private/ -o .my.cnf

## Bless files to the public repo for a specific host
$ mkrc -B my-custom-host .rcrc

## Bless files to a custom repo with a tag
$ mkrc -d ~/.dotfiles-other -t other .otherrc
```
Once you have blessed some files, inspect your homedir. You should see your configuration files are now symlinks to files within the .dotfiles and .dotfiles-private directories.

## Add a custom global rcrc file


## Test your setup
Spawn a new login shell, make sure there are no errors and that everything is working correctly. Use the following tools to debug:
```bash
$ lsrc -vvv  # What files are registered with rcm?
$ rcup -vvv  # Verify symlinks, recreate if necessary
```
## Commit the repositories
Once everything looks hunky-dory, it's time to commit and push:
```bash
$ cd ~/.dotfiles
$ git add .
$ git ci
$ git push
...

## Do the same for any other repos
$ cd ~/.dotfiles-private
...
```