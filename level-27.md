# Level 19 -> Level 20
## Objective:
Use the SetUID executable program in the home directory to access the `bandit27` password file inside the usual `/etc/bandit_pass` directory.
## Key Concepts & Commands:
- `SetUID`: A special file permission represented with an `s` in the owner's execute position. It allows a program to run with the same privileges as the file's owner, even when another user runs it.

## Investigation & Troubleshooting 
- This level is pretty much the exact same as level 20 where I needed to set.

## Lessons Learned
I learned the practicality of SetUID which when enabled, allows regular users to gain privileges of the program owner. I also learned to distinguish the current user and the file owner, since they aren't necessarily the same. Looking deeper into this topic, also learned about SetGID which runs programs with group privileges and a sticky bit that prevents deletion and renaming fils when sharing a directory with multiple users.
