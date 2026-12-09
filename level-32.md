# Level 31 -> Level 32

## Objective:
Download the Git repository at `ssh://bandit31-git@bandit.labs.overthewire.org/home/bandit31-git/repo on port 2220`. Use the same password from `bandit31` to access `bandit31-git`. 

## Key Concepts & Commands:
- `git status`: References to specific points in a repository's history, usually used to mark versions or releases.
- `Push`: Lists the tags in a repository.
- `git add -f`: Displays information for a specified tag, commit, or other Git objects.

## Investigation & Troubleshooting 
- After downloading the Git repository just like the previous level, I cloned it into a folder named `repo-level-31` to keep my folders organized.

```bash
GIT_SSH_COMMAND="ssh -p 2220" git clone ssh://bandit31-git@bandit.labs.overthewire.org/home/bandit31-git/repo repo-level-31
```

- Inside the repository was a `README.md` file. The file provided instructions to create a `key.txt` file and push it to the remote repository.

```bash
cat README.md

This time your task is to push a file to the remote repository.

Details:
    File name: key.txt
    Content: 'May I come in?'
    Branch: master

```
- To start, I created the `key.txt` file with `nano` with the necessary file contents.

```bash
nano key.txt
```

- 

## Lessons Learned
In this lab, I learned tags can be used to identify specific points a repository's history. Although they're most commonly used to mark versions or releases, they can also be used to make notes on the commit history or branches. I also learned the difference between lightweight and annotated tags and how they can be useful when working with Git.

