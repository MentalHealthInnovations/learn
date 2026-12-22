# 00. Setup

## 1. Check whether you already have git

```
git --version
```

If that prints a version, you have git and can skip to the next section. If macOS offers to install the command line tools, accept, and it installs git among them. On Homebrew:

```
brew install git
```

Any version from the last few years is fine. Nothing here depends on a recent feature.

## 2. Tell git who you are

```
git config --global user.name "Your Name"
git config --global user.email "you@example.org"
```

Every commit you make carries that name and address, and they are part of the commit forever: changing the setting afterwards does not change commits already made. Use your work address rather than a personal one, because this repository is public.

## 3. Set two defaults

```
git config --global init.defaultBranch main
git config --global core.editor "nano -w"
```

The first names the branch a new repository starts on. Git's own default is still `master`, and GitHub's is `main`, so setting it saves a rename in every repository you create.

The second is the editor git opens when it needs prose from you, which is mostly commit messages. Use whatever you can get out of again: `nano -w` if you are unsure, `code --wait` for VS Code, `vim` if you already know it.

## 4. See where settings live

```
git config --list --show-origin
```

Each line says which file the setting came from. Three files matter, and the one nearest the repository wins:

- A system file, set up by whoever installed git.
- `~/.gitconfig`, which is what `--global` writes and where everything above went.
- `.git/config` inside a repository, which `git config` without a flag writes and which applies to that repository alone.

The third is how you use a different email address on one repository without changing the others.

## 5. Make somewhere to practise

```
mkdir -p ~/git-practice
cd ~/git-practice
```

Steps 01 to 03 live here. It is a throwaway directory, disconnected from anything on GitHub, so every mistake you make in it is free. Delete it when you finish step 03.

## Done

Move on to [01-repository](01-repository.md).
