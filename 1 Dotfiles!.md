This wiki outlines how you can manage your dotfiles across multiple hosts using just a few simple tools. The goals of this project are to be able to **backup, restore, deploy and sync** a global set of dotfiles to any machine, and to allow indvidual hosts to add new dotfiles or override existing ones as needed.

## Concept
We are going to be placing our dotfiles in a web-hosted repository so they are easily accessible from any machine with an internet connection. When setting up new user account on a host, we will simply clone our dotfiles from the master repo and then keep them updated by pulling down any new changes. As stated before, **we are going to be using git and GitHub for these tasks** although any VCS could work here.

Next, to package the dotfiles as a repository, we will need to collate all of the files into a single directory. However, since dotfiles by nature must live in the root of your homedir, we will have to symlink the files back to the root so they are properly sourced by the OS.

If you are managing just a few dotfiles, then creating the symlinks isn't a big deal but if you have many dotfiles or many dotfile repositories, then this can quickly become tedious work. This is where the second tool, rcm, comes into play. **rcm is a suite of tools specifcally designed to help you manage your dotfiles.** It will, among other things, automatically create these symlinks for you.

We will cover rcm in more depth, but first let's get both tools installed.