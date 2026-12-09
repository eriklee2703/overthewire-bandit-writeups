# Level 22 -> Level 23: Using MD5 Hashes and Command Substitution

## Objective:
Investigate the scheduled cron job by examining /etc/cron.d/ and the shell script it executes to understand how it generates a filename and stores the next password.

## Key Concepts & Commands:
- `whoami`: Prints the username of the current account.
- `md5sum`: Creates an MD5 hash.
- `$(command)`: This stores an executed command as a variable.
- `cut -d ' ' -f 1`: Extracts specified sections of text based on the delimiter and field number.

## Investigation & Troubleshooting 
- Like the previous level, started by listing all the files in `/etc/cron.d/` in long format using `ls -l`.

```bash
ls -l /etc/cron.d/`
-r--r----- 1 root root  47 Oct 25 13:37 behemoth4_cleanup
-rw-r--r-- 1 root root 127 Oct 26 15:51 clean_tmp
-rw-r--r-- 1 root root 120 Oct 25 13:37 cronjob_bandit22
-rw-r--r-- 1 root root 122 Oct 25 13:37 cronjob_bandit23
-rw-r--r-- 1 root root 120 Oct 25 13:37 cronjob_bandit24
-rw-r--r-- 1 root root 188 Feb 13  2026 e2scrub_all
```
- This time displayed the contents of `cronjob_bandit23` to examine its scheduled task since I'm currently logged in as `bandit22`.

```bash
cat /etc/cron.d/cronjob_bandit23
@reboot bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
* * * * * bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
```
- I identified that this scheduled task executes a script from `/usr/bin/cronjob_bandit23.sh` every minute under the `bandit23` user.
- Further inspected the shell script using `cat` to display its contents.

```bash
cat /usr/bin/cronjob_bandit23.sh
#!/bin/bash

myname=$(whoami)
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

cat /etc/bandit_pass/$myname > /tmp/$mytarget
```
- The script uses `whoami` to identify which user is executing the task and saves the result in a `myname` variable.
- The next line creates an MD5 hash from the text "I am user" followed by the `myname` variable. The `cut command` extracts only the hash itself from the output.
- Initially, I used `whoami` in my terminal where it printed `bandit22`. However, I realized from the cron job's perspective, the script executes as `bandit23`.
- To identify the hash the script runs, I needed to run the command myself to recreate the hash. 

```bash
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
8ca319486bfbbc3663ea0fbe81326349
```
- Used the resulting hash as the filename to retrieve the password.

```bash
cat /tmp/8ca319486bfbbc3663ea0fbe81326349
***********
```

## Lessons Learned
I learned about storing command outputs into variables and combining multiple commands with pipes. I also learned how `md5sum` creates hashes the exact inputs affects the resulting hash. Lastly, I realized the importance of understanding commands from the scheduled task's perspective, rather than viewing how I would execute the commands.
