# Level 27 -> Level 28: Cloning a Git Repository

## Objective:
Download the Git repository at `ssh://bandit27-git@bandit.labs.overthewire.org/home/bandit27-git/repo on port 2220`. Use the same password from `bandit27`  to access `bandit27-git`. Make sure Git is installed locally on your device.

## Key Concepts & Commands:
- `git`: A version control system that tracks changes to files and maintains their version history.
- `git --version`: Checks whether Git is installed and displays its version.
- `GIT_SSH_COMMAND`: An environment variable that allows you to specify SSH options Git uses when connecting to a remote repository.
- `git clone`: Creates a local copy of an existing Git repository, including its files and version history.

## Investigation & Troubleshooting 
- Before working on the level, I needed to familiarize myself with Git. Git is a software tool that tracks changes to files over time. It maintains version history with snapshots of files and their specific changes.
- In order to use Git, I first checked whether it was installed on my Mac using `git --version`.

```bash
git --version
git version 2.39.5 (Apple Git-154)
```
- A Git repository is a directory that contains project files along with Git's version history and metadata. In order to retrieve the Git repository, I needed to use `git clone` to create a local copy on my computer.
- This level also specifies that the Git repository is on port 2220. However, I couldn't simply just run SSH port option to the repository URL. I needed to specify the SSH command Git should use through the `GIT_SSH_COMMAND` environment variable. This allows to pass SSH-specific options, such as `-p 2220`. With all the pieces necessary, I retrieved the repository with this format: `GIT_SSH_COMMAND="command" git clone <repository>`.

```bash
GIT_SSH_COMMAND="ssh -p 2220" git clone ssh://bandit27-git@bandit.labs.overthewire.org/home/bandit27-git/repo
Cloning into 'repo'...
```
- The SSH connection prompted me for a password where I used the `bandit27` password I retrieved from the previous level to successfully clone `bandit27-git`.

```bash
cd repo
ls -la
...
drwxr-xr-x  12 erik_lee  staff   384 Dec  7 15:57 .git
-rw-r--r--   1 erik_lee  staff    68 Dec  7 15:57 README
```
- Listing the files in the repository, I identified a file named `README`. Inside the file was the password for `bandit28`.

```bash
cat README
The password to the next level is: [REDACTED]
```
## Lessons Learned
In this lab, I learned about Git and how to clone a remote repository onto my local machine. I also learned how Git uses SSH to connect to remote repositories and how to specify additional SSH options, such as a non-default port, using `GIT_SSH_COMMAND`.
