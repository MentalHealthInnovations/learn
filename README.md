# Learn

Two hands-on tracks. Each is a sequence of numbered steps you work through at a keyboard, building one thing up rather than reading about it.

| Track | What you come out with |
| --- | --- |
| [git](git/) | Commits, branches, remotes and merges you have made and undone yourself, and a reviewed pull request |
| [iac](iac/) | One Terraform configuration built from a single file, then rebuilt with OpenTofu and Terragrunt |

Start with git if you have not used it beyond `clone` and `commit`. The IaC track assumes you can take a branch, commit, push and raise a pull request, which is what the git track teaches.

You work in `<track>/workspaces/your-name/`, on your own branch. Nobody's directory touches anyone else's, so everyone's pull requests against `main` can be merged independently.

## This repository is public

Everything you write here, including your branch, your pull request and your commit messages, is readable by anyone.

"Could this be public?" is a stronger test than "is this tidy enough", and it is harder to let slip. This also lets other charities read a real infrastructure repository rather than a sanitised template.

Never commit:

- Secrets of any kind. Keys, tokens, passwords, certificates, connection strings with credentials in them.
- Service-user data. For a mental health organisation this is the absolute line.
- Staff personal-life data. Personal email addresses, home addresses, HR records.
- Internal references. Ticket keys, internal-only URLs, the names of internal tools and chat channels.
- Real production bucket names, host names, and private addresses.

A secret that a running system needs is supplied at the point it runs, from an identity the machine already holds or from a secret store it can read, so that the value never exists in a file at all. [Step 07 of the IaC track](iac/07-mhi-infra.md) shows what that looks like in practice.

## Tools

[mise.toml](mise.toml) pins the versions of everything the IaC track installs, and [.pre-commit-config.yaml](.pre-commit-config.yaml) holds the checks that run on each commit. The git track needs neither: git alone is enough, and its [step 00](git/00-setup.md) sets that up.
