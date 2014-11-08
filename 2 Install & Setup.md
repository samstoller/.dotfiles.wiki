## Tools
For **each** host you wish to manage, you will want to install the following tools:

* [git](http://git-scm.com/downloads): A VCS
* [rcm](https://github.com/thoughtbot/rcm): A command-line management suite for dotfiles

As stated before, we are also going to be using a Git hosted-repository service like GitHub, but any one will do as long as you have the ability to set up private repositories. You will want at least one private repository in which to store your secrets (.my.cnf, github user info, AWS keys, etc.).

**NOTE:** You can substitute any VCS system in place of git but I will only cover git and GitHub in this wiki.

Git should be installed by default on most modern *NIX machines and is most likely installed already on all your hosts. Should it not, see [Installing Git](http://git-scm.com/book/en/Getting-Started-Installing-Git) for instructions.

rcm is available on OSX as a brew package (see below) and other flavors of *NIX. If you are not a Homebrew user, the [rcm project home](https://github.com/thoughtbot/rcm) has ample instructions.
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

By default, rcm is configured to look for dotfiles in the ~/.dotfiles directory, so it makes sense for this to also be the name and location of your core repo. If you want to change these settings, you will need to configure rcm (edit the DOTFILES_DIR setting in the .rcrc file). Please read the rcm docs for more info on this. Going forward this tutorial will assume the above naming schema.

This wiki also assumes you do not have an existing .dotfiles directory and that you are not currently using another system to manage your dotfiles. If so, again, you will need to refer to the rcm docs for guidance or start fresh.

If you would prefer to not commit your private dotfiles to ANY repository, you can simply continue to maintain your secrets and private files as you currently are. If that is the case you will just leave your secrets alone and ignore any part of this tutorial that deals with the .dotfile-private repo.

### Public vs. private
If you don't wish to share your dotfiles with the world, a _private_ .dotfiles repository is perfectly fine. Choice is yours. Just please, for the love of the internet, **don't store your secrets in a public repository**, mmk?

In the case of a private .dotfiles, you may be tempted to omit the .dotfiles-private directory altogether and you could as you wouldn't be submitting secrets to a public repo. However, one thing to keep in mind is that if you decide to change from a private to public repo in the future, **your secrets and keys would still be available in your git history**. For this reason and to follow best practices, I recommend keeping your secrets separated from your the rest of your files regardless of your visibility settings.