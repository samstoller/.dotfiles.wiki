This wiki outlines how you can manage your dotfiles across multiple hosts using just a few simple tools. The goals of this project are to be able to **backup, restore, deploy and sync** a global set of dotfiles to any machine, and to allow indvidual hosts to add new dotfiles or override existing ones as needed.

For **each** host you wish to manage, you will want to install the following tools:

* [git](http://git-scm.com/downloads): A VCS
* [rcm](https://github.com/thoughtbot/rcm): A command-line management suite for dotfiles

For this implemention, we are also going to be using a Git hosted-repository service like GitHub, but any one will do as long as you have the ability to set up private repositories. You will want at least one private repository in which to store your secrets (.my.cnf, github user info, AWS keys, etc.).

<span style="color:red">Note:</span> You can substitute any VCS system in place of git but I will only cover git and GitHub in this wiki.