# Level 31 -> Level 32: Adding, Committing, and Pushing Changes to Git

## Objective:
Download the Git repository at `ssh://bandit31-git@bandit.labs.overthewire.org/home/bandit31-git/repo on port 2220`. Use the same password from `bandit31` to access `bandit31-git`. 

## Key Concepts & Commands:
- `Push`: Sends local commits a remote repository to update its contents.
- `git add -f`: Forcefully stages a file, even if normally was ignored by `gitignore`.
- `git commit`: Records staged changes as a commit in the repository's history.
- `git push -u`: Pushes commits to a remote branch and sets it as the upstream branch for future push and pulls.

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
- Before continuing, I want to go over the Git workflow, from creating a file to sending it to a remote repository. After a file is created, the file is sent to the staging area. This acts as a middle ground where files are selected to be added to the next commit. A commit records those staged changes as a snapshot in the repository's history. A commit can be pushed to the remote repository. Pulling is when the local machine retrieves changes from the remote repository.
- Now to start, I created the `key.txt` file using `nano` with the required file contents.
- Once I created the file in the local repository, I needed add it to the staging area.

```bash
git add -f key.txt
```
- Normally, `git add` is used to stage files to the next commit. However, the repository had a `.gitignore` rule that prevented `key.txt` from being added normally. The `-f` forcefully adds the file, overriding the rule.
- I then created a commit to save the staged changes in the repository's history.

```bash 
git commit -m "Add key.txt"
```
- A commit records the staged changes as a snapshot in the repository's history. The `-m` option allows me to add a message describing the changes made in the commit.
- Finally, I needed to send the commit to the remote repository. I used the following command:

```bash
GIT_SSH_COMMAND="ssh -p 2220" git push -u origin master
```
- `GIT_SSH_COMMAND` was necessary since the default connection was to port 22.
- `-u` option sets the upstream branch so that in the future, I can reference the `master` branch as just `git push` or `git pull` without having to specify the whole name.
- After pushing, the server displayed the password for the next and final level.

```bash
Well done! Here is the password for the next level.
[Bandit password 32]
```
## Lessons Learned
In this lab, I learned to work through a Git workflow, from creating and staging a file, to sending a commit to the remote repository. I also learned how to force add a file that would normally be ignored and setting an upstream branch with the `-u` option.

