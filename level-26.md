# Level 25 -> Level 26

## Objective:

Logging in to bandit26 from bandit25 should be fairly easy… The shell for user bandit26 is not /bin/bash, but something else. Find out what it is, how it works and how to break out of it.

NOTE: if you’re a Windows user and typically use Powershell to ssh into bandit: Powershell is known to cause issues with the intended solution to this level. You should use command prompt instead.

## Key Concepts & Commands:
- `/etc/passwd`: A background service that automatically runs commands or scripts at scheduled times.
- `crontab`: A configuration format used to define a scheduled task. This involves how often to execute, which user should run it, and which command or script to execute. 
- `cron job`: The individual scheduled command or script.
- `/etc/cron.d/`: The directory containing all the configuration files for scheduled tasks.
- `Shell Script`: A file that contains a sequence of commands to automate a task.

## Investigation & Troubleshooting 
- To find what type of shell `bandit26` was using, I opened the `passwd` file inside the `etc` directory. The `passwd` file contains essential meta for every local user account.
```bash
cat /etc/passwd
...
bandit24:x:11024:11024:bandit level 24:/home/bandit24:/bin/bash
bandit25:x:11025:11025:bandit level 25:/home/bandit25:/bin/bash
bandit26:x:11026:11026:bandit level 26:/home/bandit26:/usr/bin/showtext
bandit27:x:11027:11027:bandit level 27:/home/bandit27:/bin/bash
```
- I noticed that user `bandit26` did in fact not use `bash` but instead used a shell called `showtext`.

## Lessons Learned
I learned how cron automatically executes commands or a script on a scheduled basis. I also learned how to interpret cron job syntax and determine how often a task is executed based on the scheduling fields (`* * * * *`). Additionally, I can now trace a scheduled task from its configuration file to the shell script it executes to investigate what actions were executed. This level shows how the security implications of improperly configured file permissions can potentially expose sensitive information, even if the information is stored in a protected directory.
