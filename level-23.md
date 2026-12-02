# Level 22 -> Level 23

## Objective:
Investigate the scheduled cron job by examining /etc/cron.d/ and the shell script it executes to understand how it generates a filename and stores the next password.

NOTE: Looking at shell scripts written by other people is a very useful skill. The script for this level is intentionally made easy to read. If you are having problems understanding what it does, try executing it to see the debug information it prints.
## Key Concepts & Commands:
- `cron`: A background service that automatically runs commands or scripts at scheduled times.
- `crontab`: A configuration format used to define a scheduled task. This involves how often to execute, which user should run it, and which command or script to execute. 
- `cron job`: The individual scheduled command or script.
- `/etc/cron.d/`: The directory containing all the configuration files for scheduled tasks.
- `Shell Script`: A file that contains a sequence of commands to automate a task.

## Investigation & Troubleshooting 
- Started by listing all the files in `/etc/cron.d/` in long format using `ls -l`.

```bash
ls -l /etc/cron.d/`
-r--r----- 1 root root  47 Oct 25 13:37 behemoth4_cleanup
-rw-r--r-- 1 root root 127 Oct 26 15:51 clean_tmp
-rw-r--r-- 1 root root 120 Oct 25 13:37 cronjob_bandit22
-rw-r--r-- 1 root root 122 Oct 25 13:37 cronjob_bandit23
-rw-r--r-- 1 root root 120 Oct 25 13:37 cronjob_bandit24
-rw-r--r-- 1 root root 188 Feb 13  2026 e2scrub_all
```
- Identified `cronjob_bandit22` was most likely the file I needed to investigate since I was currently logged in as `bandit21`.
- Displayed the contents of `cronjob_bandit22` to examine its scheduled task.

```bash
cat /etc/cron.d/cronjob_bandit22
@reboot bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
* * * * * bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
```
- After researching to understand the cron format, I identified that this scheduled task executes a script from `/usr/bin/cronjob_bandit22.sh` running as the `bandit22` user every minute.
- To further inspect what the shell script is executing, used `cat` to display its contents.

```bash
cat /usr/bin/cronjob_bandit22.sh
#!/bin/bash
chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
```
- The first line is called a `shebang`, which tells the script to interpret the lines as Bash.
- The second line changes the permissions of a temporary file, giving the owner read and write access and group and other users read access.
- The last line reads the contents of the `bandit22` password file and copies it into the temporary file with the output redirection operator.
- Finally, I used `cat` to retrieve the password from the temporary file.

```bash
cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
***********
```

## Lessons Learned
I learned how cron automatically executes commands or a script on a scheduled basis. I also learned how to interpret cron job syntax and determine how often a task is executed based on the scheduling fields (`* * * * *`). Additionally, I can now trace a scheduled task from its configuration file to the shell script it executes to investigate what actions were executed. This level shows how the security implications of improperly configured file permissions can potentially expose sensitive information, even if the information is stored in a protected directory.
