# Level 32 -> Level 33: Escaping the Uppercase Shell with `$0`

## Objective:
After all this git stuff, it’s time for another escape. Good luck!

## Key Concepts & Commands:
- `$0`: A special shell variable that tells you which shell is currently running. `$0` on its own can start another shell.

## Investigation & Troubleshooting 
- While still logged into the `bandit31` SSH session, I wanted to first investigate a couple things before proceeding since not much information was given.
- I first inspected `/etc/passwd` to see which shell was assigned to `bandit32`.

```bash
cat /etc/passwd
bandit30:x:11030:11030:bandit level 30:/home/bandit30:/bin/bash
bandit31:x:11031:11031:bandit level 31:/home/bandit31:/bin/bash
bandit32:x:11032:11032:bandit level 32:/home/bandit32:/home/bandit32/uppershell
```
- Unlike the previous levels, `bandit32` runs a program called `uppershell` instead of /bin/bash.
- I then wanted to inspect the `uppershell` program like I did in level 25 when investigating `bandit26`. However, I was denied permission when trying to read the file.
- I noticed that the executable had SUID permissions and was owned by `bandit33`. This meant the program could run with the file owner's privileges.
- Without an executable program to grant elevated privileges, I figured that solving the level did not require reading the `uppershell` program.
- After finishing my investigation on `bandit31`, I created a new SSH session with `bandit32` using the password retrieved from the previous level.
- While I was able to access the interactive shell, I was placed in a different shell called UPPERCASE SHELL rather than Bash.
- When trying to execute basic commands, I noticed that all my command inputs were converted to uppercase. As a result, none of the commands were executed successfully.

```bash
WELCOME TO THE UPPERCASE SHELL
>> echo hi
sh: 1: ECHO: Permission denied
>> whoami
sh: 1: WHOAMI: Permission denied
```
- I came across the special shell variable `$0`. This variable tells you which shell is currently running. Simply entering `$0` by itself launched another shell, which allowed me to run commands normally.
- Once I escaped the UPPERCASE SHELL, I retrieved the password from the password file.

## Lessons Learned
From this lab, I learned about the special shell variable `$0` that can be used to launch another shell. I also learned how restricted shells can limit command execution and how understanding shell behavior can help identify ways around those restrictions.

