# 01. Make a repository

```
cd ~/git-practice
```

## 1. Create it

```
git init
```

```
Initialized empty Git repository in /Users/you/git-practice/.git/
```

That made one thing: a `.git` directory. Everything git knows about this project lives inside it, and the rest of the directory is just your files. Delete `.git` and you are left with an ordinary folder, with no history and nothing to recover.

```
ls .git
```

Among what it prints are `HEAD`, `config`, `hooks`, `index`, `logs`, `objects` and `refs`. Two of those come up repeatedly. `objects` holds every version of every file you commit. `HEAD` is a note of which commit you are currently standing on.

## 2. Ask git where you are

```
git status
```

```
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

Run `git status` constantly. It is the one command that tells you what state you are in, and it ends most of its answers with the command it expects next.

## 3. Write a file

Put something in `notes.md`. Anything, as long as it is yours:

```
# Notes

Things I have learned about git.
```

```
git status
```

```
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	notes.md

nothing added to commit but untracked files present (use "git add" to track)
```

Untracked means git can see the file and is not looking after it. Creating a file does not put it in a repository.

## 4. Stage it

```
git add notes.md
git status
```

```
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   notes.md
```

`add` does not save anything. It puts a copy of the file, as it is right now, into a holding area called the index or the staging area. What you commit is the index, not the files on your disk.

Name the files you mean. `git add .` stages everything that changed, including the half-finished thing you forgot about and the file with a password in it.

## 5. Commit it

```
git commit -m "docs: start a notes file"
```

```
[main (root-commit) 71b45f5] docs: start a notes file
 1 file changed, 3 insertions(+)
 create mode 100644 notes.md
```

`71b45f5` is the start of the commit's name, and yours will be different: it is a hash of the content, who made it, when, and which commit came before. Change any of that and it is a different commit with a different name.

`root-commit` means this one has nothing before it. It happens once per repository.

```
git status
```

```
On branch main
nothing to commit, working tree clean
```

Clean means your disk, the index and the last commit all hold the same content.

## 6. Watch the three places come apart

This is the part that repays a slow read. Add a line to `notes.md`:

```
A commit is a snapshot, not a set of changes.
```

Stage it, then add another line to the same file without staging that one:

```
git add notes.md
```

```
Staging is a separate act from committing.
```

```
git status
```

```
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   notes.md

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   notes.md
```

One file, listed twice, because there are three versions of it and no two agree:

- **The working tree**, the file on your disk, with both new lines.
- **The index**, holding what you staged, with the first new line only.
- **HEAD**, the last commit, with neither.

A commit turns the index into history. That is the whole of it, and most confusing git moments are one of these three being somewhere you did not expect.

Stage the second line too, then commit both:

```
git add notes.md
git commit -m "docs: note what a commit and the index are"
```

## 7. Tell git what to leave alone

Some files should never be committed: build output, logs, anything with a credential in it. Make one:

```
echo "noise nobody needs to keep" > scratch.log
```

Then a `.gitignore` in the same directory:

```
# Log files are output, not source.
*.log
```

```
git status --short
```

```
?? .gitignore
```

`scratch.log` is gone from the list. `??` is the short form of untracked, and `.gitignore` itself is untracked because you have not committed it yet. It is a file like any other, and it belongs in the repository so that everyone ignores the same things.

```
git add .gitignore
git commit -m "chore: ignore log files"
```

Ignoring works on untracked files only. A file you have already committed goes on being tracked no matter what you add to `.gitignore` afterwards.

## Check yourself

```
git log --oneline
```

```
a209932 chore: ignore log files
0007036 docs: note what a commit and the index are
71b45f5 docs: start a notes file
```

Three commits, newest first, your hashes not these. If you have three, you are where the next step starts.

## Done

Move on to [02-history](02-history.md).
