## Concept
We are going to be placing our dotfiles in a web-hosted repository so they are easily accessible from any machine with an internet connection. When setting up new user account on a host, we will simply clone our dotfiles from the master repo and then keep them updated by pulling down any new changes. As stated before, we are going to be using git and GitHub for these tasks although any VCS could work here.

Next, to package the dotfiles as a repository, we will need to collate all of the files into a single directory. However, since dotfiles by nature must live in the root of your homedir, we will have to symlink the files back to the root so they are properly sourced by the OS.

If you are managing just a few dotfiles, then creating the symlinks isn't a big deal but if you have many dotfiles or many dotfile repositories, then this can quickly become tedious work. This is where the second tool, rcm, comes into play. Rcm is a suite of tools specifcally designed to help you manage your dotfiles. It will, among other things, automatically create these symlinks for you.

We will cover rcm in more depth, but first let's get both tools installed.

## Tools
For **each** host you wish to manage, you will want to install the following tools:

* [git](http://git-scm.com/downloads): A VCS
* [rcm](https://github.com/thoughtbot/rcm): A command-line management suite for dotfiles

For this implemention, we are also going to be using a Git hosted-repository service like GitHub, but any one will do as long as you have the ability to set up private repositories. You will want at least one private repository in which to store your secrets (.my.cnf, github user info, AWS keys, etc.).

<span style="color:red">Note:</span> You can substitute any VCS system in place of git but I will only cover git and GitHub in this wiki.

## Installation
Git should be installed by default on most modern *NIX machines and is most likely installed already on all your hosts. Should it not, see [Installing Git](http://git-scm.com/book/en/Getting-Started-Installing-Git) for instructions.

rcm is available on OSX as a brew package (see below) and other flavors of *NIX. The rcm project home has good instructions both [here](https://github.com/thoughtbot/rcm) and [here](https://github.com/thoughtbot/rcm/blob/master/INSTALL).
```bash
## Easy OSX install via Homebrew
$ brew install git
$ brew tap thoughtbot/formulae
$ brew install rcm
```
## The repositories
Now that we have the relevant tools installed, let's define a repository schema:

1. A hosted repository called **.dotfiles** for the core files.<br />This can be either a _public_ or _private_ repository.
2. A hosted repository called **.dotfiles-private** for your keys and secrets.<br />This should be a _private_ repository.

By default, rcm is configured to look for dotfiles in the ~/.dotfiles directory, so it makes sense for this to also be the name and location of your core repo. If you want to change these settings, you will need to configure rcm (edit the DOTFILES_DIR setting in the .rcrc file). I will cover more advanced rcm topics later but going forward this tutorial will assume the above naming schema.

One varation on this setup is to omit the second repository for your private files. You can simply continue to maintain your secrets and private files as you currently are. If that is the case you will just leave your secrets alone and ignore any part of this tutorial that deals with the .dotfile-private repo.

### Public vs. private
If you don't wish to share your dotfiles with the world, a _private_ .dotfiles repository is perfectly fine and then you wouldn't need to worry about sharing secrets publically and could omit the second repository. Choice is yours. Just please, for the love of the internet, don't store your secrets in a public repository, mmk?

One other thing to keep in mind is that if you decide to change from a private to public repo in the future, your secrets and keys would still be available in your git history. For this reason and best practices, I recommend keeping your secrets separated from your the rest of your files regardless.