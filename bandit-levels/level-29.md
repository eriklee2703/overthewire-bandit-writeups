# Level 28 -> Level 29: Inspecting Git Commit History

## Objective:
Download the Git repository at `ssh://bandit28-git@bandit.labs.overthewire.org/home/bandit28-git/repo on port 2220`. Use the same password from `bandit28` to access `bandit28-git`. 

## Key Concepts & Commands:
- `commit`: A saved snapshot of a repository at a specific moment in time.
- `git log --oneline`: Displays the commit history in a condensed, single-line format.
- `git show <commit-id>`: Displays information about a specific commit, including changes made.

## Investigation & Troubleshooting 
- I downloaded the Git repository just like the previous level. Since I already had a folder named `repo` from the last level, I renamed the repository to `repo-level-28` to keep them separate.

```bash
GIT_SSH_COMMAND="ssh -p 2220" git clone ssh://bandit28-git@bandit.labs.overthewire.org/home/bandit28-git/repo repo-level-28
```

- Inside the repository, I found a `README.md` file. However, when displaying its contents, I noticed the password had been redacted.

```bash
cat README.md

# Bandit Notes
Some notes for level29 of bandit.

## credentials

- username: bandit29
- password: xxxxxxxxxx
```
- I realized that the current version of the file must've removed the password.
- Since Git tracks changes to files through commits, I wanted to see if an earlier version contained the original password.
- In order to check the version history of a file, I used `git log --oneline` to get a condensed view of the commit history.

```bash
git log --oneline
801b85f (HEAD -> master, origin/master, origin/HEAD) fix info leak
df10da1 add missing data
388bcd3 initial commit of README.md
```
- I identified three separate commits with their abbreviated hashes. the commit messages gave me an idea of what changes had been made. The top commit in particular, named "fix info leak," suggests that someone had removed sensitive information. To view the changes made, I used `git show` followed by its commit hash.

```bash
git show 801b85f
...
 - username: bandit29
-- password: [Bandit 29 Password]
+- password: xxxxxxxxxx
```
- The output shows that the password had been removed and replaced with X's.
- I also wanted to understand the full version history. So, I also viewed the contents of the other two commits.
- For the full picture, the original commit created the `README` file with "<TBD>" as the password. The second commit added the actual password. Finally, the last commit removed the password and replaced it with X's.

## Lessons Learned
From this lab, I learned how Git tracks changes through commits and allows users to look back at previous versions of a repository. I became more familiar with commands such as `git log` to view the commit history and `git show` to inspect specific commits and the changes made. This is relevant to cybersecurity where removing sensitive information from the latest version of a file doesn't necessarily remove it from the repository's history. Previous commits can still expose sensitive information, posing as a potential security risk.
