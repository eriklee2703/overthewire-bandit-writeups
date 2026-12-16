# Level 26 -> Level 27: Using a SUID Binary to Access Another User's Files
## Objective:
Use the SetUID executable program in the home directory to access the `bandit27` password file inside the usual `/etc/bandit_pass` directory.
## Key Concepts & Commands:
- `SetUID`: A special file permission represented with an `s` in the owner's execute position. It allows a program to run with the same privileges as the file's owner, even when another user runs it.

## Investigation & Troubleshooting 
- This level is identical to level 20 where I needed to run the `bandit27-do` executable to gain `bandit27` privileges.
- I used `./bandit27-do` to run `cat` to access the `/etc/bandit_pass/bandit27` file.

```bash
./bandit27 cat /etc/bandit_pass/bandit27
*********
```

## Lessons Learned
The problem description for this level provided very few hints, so I had to figure out what steps to take on my own. This gave me an opportunity to practice troubleshooting and problem-solving without relying on much information.
