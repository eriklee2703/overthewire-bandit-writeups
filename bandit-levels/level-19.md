# Level 18 -> Level 19: Executing Commands Through SSH

## Objective:
The `.bashrc` has been modified to log the user out when attempting to access the interactive shell through SSH. However, the password, is stored in a file called `readme` in the home directory. Find a way to obtain the password in the file without needing to open the interactive shell.

## Key Concepts & Commands:
- `.bashrc`: A configuration file containing commands and settings that are executed when an interactive Bash shell starts.
- `ssh`: SSH can allow users to execute commands directly on a remote machine without having to open the interactive shell.

## Investigation & Troubleshooting 
- This level requires executing commands remotely without opening the interactive shell.
- In the `ssh --help` page, shows how to execute commands from the local terminal.
```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```
- This executed the `cat` command directly from the local terminal.
- After submitting the current level password, the command returned the next level's password before ending the SSH session.

## Lessons Learned
I learned how to execute commands on a remote machine without having to open the interactive shell. I also learned about `.bashrc`, which is a bash configuration file that executes commands when the interactive shell is opened and can be modified to prevent users from accessing the shell normally. 
