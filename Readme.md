# GitHub Foundations

## Key idea
**Git** tracks versions of files on my computer. **GitHub** hosts Git repos online and adds collaboration tools such as pull requests and issues.

Edit file → `git add` → `git commit` → `git push`

## Commands I've used

### Setup (once per computer)
| Command | What it does |
|---|---|
| `git config --global user.name "name"` | Sets the name on my commits |
| `git config --global user.email "email"` | Sets the email on my commits |
| `git config --global init.defaultBranch main` | Names the first branch `main` in new repos |
| `git config --global --list` | Shows my global settings |

### Create a repo and commit
| Command | What it does |
|---|---|
| `git init` | Turns a folder into a Git repo |
| `git status` | Shows my branch and any changed, staged, or untracked files |
| `git add Readme.md` | Stages the file for the next commit |
| `git commit -m "message"` | Saves the staged changes to local history |
| `git log --oneline` | Lists commits, one per line |

### Connect to GitHub
| Command | What it does |
|---|---|
| `git remote add origin <url>` | Saves the GitHub repo's URL as `origin` |
| `git remote -v` | Shows the saved URLs |
| `git push -u origin main` | Uploads commits and links local `main` to GitHub's |

### Branches
| Command | What it does |
|---|---|
| `git switch -c add-study-notes` | Creates a branch and switches to it |
| `git branch` | Lists local branches (`*` marks the current one) |

## My commits
| ID | Message | What it did |
|---|---|---|
| `4c8de5b` | initial Commit | Added `Readme.md` with one line |

## Mistakes I learned from
- `user.name"name"` didn't save my name: it needs a space before the quote.
- `' add-study-notes'` was rejected: branch names can't contain spaces.