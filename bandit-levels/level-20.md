# Level 19 -> Level 20: Using a SUID Binary to Execute Commands
## Objective:
Use the SetUID executable program in the home directory to access the `bandit20` password file inside the usual `/etc/bandit_pass` directory.
## Key Concepts & Commands:
- `SetUID`: A special file permission represented with an `s` in the owner's execute position. It allows a program to run with the same privileges as the file's owner, even when another user runs it.

## Investigation & Troubleshooting 
- Listed the files in the home directory and found an executable file named `bandit20-do`.
- When checking its permissions using the the long listing format, discovered the owner of the file was `bandit20`, even though the current user was `bandit19`.
- This level is unique because normally, I wouldn't have access to the `bandit20` file logged in as `bandit19`. However, the `bandit20-do` executable enables `bandit20` privileges to open this file without needing to switch users.
- Used `./bandit20-do` to run `cat` can access the `bandit20` file.

```bash
ls -l bandit20-do
-rwsr-x--- 1 bandit20 bandit19 14880 Oct 25 13:37 bandit20-do

./bandit20-do cat /etc/bandit_pass/bandit20
**************
```

## Lessons Learned
I learned the practicality of SetUID which when enabled, allows regular users to gain privileges of the program owner. I also learned to distinguish the current user and the file owner, since they aren't necessarily the same. Looking deeper into this topic, also learned about SetGID which runs programs with group privileges and a sticky bit that prevents deletion and renaming fils when sharing a directory with multiple users.
