# Git, from first principles

Make a repository, fill it with commits, take it apart and put it back together. Everything in steps 01 to 03 happens in a throwaway repository on your own disk, so there is nothing to break and nobody watching.

Take the steps in order. Each one works on what the last left behind.

Steps 04 to 06 move to this repository, where you work in `git/workspaces/your-name/`, on your own branch, and finish with a pull request. Nobody's directory touches anyone else's, so everyone's can be merged.

## Start here

Work through [00-setup](00-setup.md) first. It installs git and tells it who you are.

## The steps

| Step | What you build | What it teaches |
| --- | --- | --- |
| [01-repository](01-repository.md) | A repository with a handful of commits in it | `init`, `add`, `commit`, `status`, and the three places a file can be |
| [02-history](02-history.md) | Nothing new. Reading, not writing. | `log`, `show`, `diff` against the index and against a commit |
| [03-branches](03-branches.md) | Two lines of work in one repository | What a branch is, `switch`, and what moves when you commit |
| [04-remotes](04-remotes.md) | Your workspace in this repository, pushed | `clone`, `origin`, tracking branches, `push`, `fetch` against `pull` |
| [05-merging](05-merging.md) | Two branches brought back together, including a conflict | Fast-forward and merge commits, the three merge methods, reading a history graph |
| [06-pull-request](06-pull-request.md) | A reviewed pull request | Opening one, responding to review with a commit, and what merging does to the history |

## Checking yourself

There is no `reference/` directory here, because what you need to compare against is the state of a repository rather than a directory of files. Each step ends with the history yours should look like, printed by a command you run.

## How to work through it

- Type the commands rather than pasting them. The muscle memory is half of what you are here for.
- Read what git prints. It is unusually good at telling you what it just did and what it expects next.
- Ask the moment you are stuck. Each step builds on the one before it.
- Everything you write in steps 04 to 06 is published. The [repository README](../README.md) has the lines that must never be crossed.
