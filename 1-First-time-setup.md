Before you get started with Git and Github in RStudio, you need to download, install and configure a few things. So please complete all the steps below before you move on to learn about the [[Github workflow|2-Github-workflow]]. If you already use Git and Github you can skip all of this.

- [1. Install Git on your machine](#1-install-git-on-your-machine)
  - [Windows](#windows)
  - [Linux (Ubuntu)](#linux-ubuntu)
  - [MacOS](#macos)
- [2: Install Github Desktop](#2-install-github-desktop)
- [3. Sign in or create a Github account](#3-sign-in-or-create-a-github-account)
- [4. Configure Git](#4-configure-git)
- [5: First time setup of the `sCaleGrassDiv` repository](#5-first-time-setup-of-the-scalegrassdiv-repository)

## 1. Install Git on your machine

### Windows

You can find a Git standalone intaller from [here](https://git-scm.com/download/win)

Download and install the correct version for your machine. Use recommended or default settings during the installation process. The options can always be changed
later if needed.

### Linux (Ubuntu)

Install Git from the terminal. Run

```sh
sudo apt-get update
sudo apt-get install git
```

Check the version of Git that you have installed with

```sh
git --version
```

### MacOS

Some versions of MacOS come with git pre-installed. To check if you already have git, open the terminal and run

```sh
git --version
```

If the terminal tells you which version of Git is installed, you can skip the next steps.

If you need to install Git, you can do this with homebrew.

```sh
brew install git
```

Then check the version and verify the installation with

```sh
git --version
```

## 2: Install Github Desktop

There are many different ways to configure Git so it works well together with remote repositories on Github. The easiest way is to use Github Desktop which
guides you through all the steps and helps you with configuration.

Github Desktop also provides an easy to use interface to work with Git repositories.

Download it from [here](https://desktop.github.com/) and install it.

## 3. Sign in or create a Github account

Open the Github Desktop app and either *Create your free account* or *Sign in to Github.com* if you already have an account:

<p align="center">
<img src="Figures/github_desktop_initial.PNG" width = "75%">
</p>

Send your account name to Selina so she can add you as a collaborator to the `sCaleGrassDiv` repository.

**Tip:** If you sign up for Github with an institutional email address, you can get a free upgrade to Github Pro.
This gives you some additional benefits like private wikis. You can always add a second email address later or change it if you leave your institution.

## 4. Configure Git

If you use Git for the first time, Github desktop will ask you to configure
Git. This is done so that all commits that you make are "signed" by you.

If you want to keep it simple, just chose to use your Github account name and
email address:

<p align="center"><img src="Figures/configure_git.PNG" width="75%"></p>

## 5: First time setup of the `sCaleGrassDiv` repository

Now you are ready to clone the repository for the `sCaleGrassDiv` project to your
machine. Cloning is only done once in the beginning to get the repository to your
machine and to make sure that the connection with Github is working.

You can open Github Desktop and search for the `sCaleGrassDiv` repository in the
search bar on the right. Select the repository and click on `Clone` on the bottom:

<p align="center"><img src="Figures/clone_repo.PNG" width="75%"></p>

In the dialogue that opens, select a convenient local path on your computer where you want to
clone the repository to. Remember this path because you need it to access the project.

<p align="center"><img src="Figures/clone_chose_path.PNG" width="50%"></p>

Now just click on `Clone` and the repository should be cloned to the specified location.
Check if everything worked correctly by going to the local path you just selected and see if the project is there.

Now you are ready to write some code and contribute it to the project. Before
you do so, please make sure you are familiar with the [[Github workflow|2-Github-workflow]].