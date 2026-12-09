# Level 29 -> Level 30: Exploring Git Branches

## Objective:
Download the Git repository at `ssh://bandit29-git@bandit.labs.overthewire.org/home/bandit29-git/repo on port 2220`. Use the same password from `bandit29` to access `bandit29-git`. 

## Key Concepts & Commands:
- `branch`: Separated line of development within a repository.
- `git switch -c --track`: Creates a local branch from a remote branch and switches to it.
- `git branch`: Displays local branches.
- `git branch -a`: Displays both branches and remote-tracking branches.

## Investigation & Troubleshooting 
- After downloading the Git repository just like the previous level, I renamed the folder name to `repo-level-29` to keep the folders separate.

```bash
GIT_SSH_COMMAND="ssh -p 2220" git clone ssh://bandit29-git@bandit.labs.overthewire.org/home/bandit29-git/repo repo-level-29
```

- Inside the repository, I found a `README.md` file. When I tried displaying its contents with `cat`, I was unable to find the password.

```bash
cat README.md

# Bandit Notes
Some notes for bandit30 of bandit.

## credentials

- username: bandit30
- password: <no passwords in production!>
```
- I also tried viewing the commit history, but it only showed a change to the username and no password.
- After doing some research, I realized that Git contains branches, meaning there was a possibility that other branches in the repository contained different information.
- I first listed branches that were local to my computer using `git branch`.

```bash
git branch

* master
```
- This showed that `master` was the only local branch on my Mac.
- To view all the branches, including remote-tracking branches, I used the `-a` option.
```bash
git branch -a

* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master
  remotes/origin/sploits-dev
```
- The repository contained two remote-tracking branches named `origin/dev` and `origin/sploits-dev`.
- To switch to these branches, I first needed to create local branches based on them.
- This can be achieved using the following the command: `git switch -c <local-branch-name> --track origin/<remote-branch-name>`.
- The `-c` option crerates a new local branch and switches to it, while `--track` connects the local branch to the corresponding remote-tracking branch.
- I first created `origin/sploits-dev` as a local branch to see if it contained any changes to the `README.md` file. However, there were no changes that revealed the password.
- I then moved to `origin/dev` to see if contained anything different.

```bash
git switch -c dev --track origin/dev

git branch
* dev
  master
  sploits
```
- After switching to `dev`, I displayed the `README.md` file again using `cat`.

```bash
cat README.md

# Bandit Notes
Some notes for bandit30 of bandit.

## credentials

- username: bandit30
- password: [Bandit 30 password]
```
- This time, I was able to find the password for the next level.

## Lessons Learned
From this level, I learned about Git branches and how they allow users to work on separate lines of development without directly affecting the main branch. Branches can be later merged into the main branch. I also learned how to identify remote-tracking branches and create local branches from them. This helped explore different versions of the repository and find information that wasn't available on the current branch.
