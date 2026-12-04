# Level 23 -> Level 24

## Objective:
Investigate the scheduled cron job by examining /etc/cron.d/ and the shell script it executes to understand how it generates a filename and stores the next password. This problem will require you to create your own script in order to move on to the next level.

## Key Concepts & Commands:
- `whoami`: Prints the username of the current account.
- `md5sum`: Creates an MD5 hash.
- `$(command)`: This stores an executed command as a variable.
- `cut -d ' ' -f 1`: Extracts specified sections of text based on the delimiter and field number.

## Investigation & Troubleshooting 
- Like in the previous two levels, started by listing all the files in `/etc/cron.d/` in long format using `ls -l`.

```bash
ls -l /etc/cron.d/`
-r--r----- 1 root root  47 Oct 25 13:37 behemoth4_cleanup
-rw-r--r-- 1 root root 127 Oct 26 15:51 clean_tmp
-rw-r--r-- 1 root root 120 Oct 25 13:37 cronjob_bandit22
-rw-r--r-- 1 root root 122 Oct 25 13:37 cronjob_bandit23
-rw-r--r-- 1 root root 120 Oct 25 13:37 cronjob_bandit24
-rw-r--r-- 1 root root 188 Feb 13  2026 e2scrub_all
```
- I displayed the contents of `cronjob_bandit24` to examine its scheduled task since I'm currently logged in as `bandit23`.

```bash
#!/bin/bash

shopt -s nullglob

myname=$(whoami)

cd /var/spool/"$myname"/foo || exit 
echo "Executing and deleting all scripts in /var/spool/$myname/foo:"
for i in * .*;
do
    if [ "$i" != "." ] && [ "$i" != ".." ];
    then
        echo "Handling $i"
        owner="$(stat --format "%U" "./$i")"
        if [ "${owner}" = "bandit23" ] && [ -f "$i" ]; then
            timeout -s 9 60 "./$i"
        fi
        rm -rf "./$i"
    fi
done
```
- This level for me took forever to understand what was going on, hitting lots of pain points to figure out what I needed to do.
- The first crucial step I needed to know was understanding the scheduled script. To summarize what the script is doing, the script executes and deletes all scripts in the `var/spool/bandit24/foo` directory. It then creates a condition within the directory, that if the list is neither `.` and `..`, then identify the file owner of the specified file. Now, if the file owner is `bandit23`, and the specified file is a regular file, then execute the script. In case the file is an infinite loop, the script will terminate the execution after 60 seconds. Finally it removes the file from the directory.
- Understanding this, I needed to create a script that exists within the `foo` directory, have `bandit23` ownership, and is a regular file. Once all conditions were met, the script itself needed to pass the `bandit24` password into a separate file, similarly to the previous level.
- First thing I did was create a temporary file using `mktemp -d` and created a file named bandit24key. I later discovered that it was necessary to change the permissions of the `/tmp` directory with `chmod 777` to enable `bandit24` to access the directory and create the password output file inside it.

```bash
mktemp -d
/tmp/tmp.iAuhoiS19S
touch /tmp/tmp.iAuhoiS19S/bandit24key
chmod 777 /tmp/tmp.iAuhoiS19S
```
- Next, I created a nano file within `foo` directory and named it firstscript.sh.

```bash
nano /var/spool/bandit24/foo/firstscript.sh
```

- In this directory, I created a script to read the `bandit24` password and redirect its contents into `bandit24key`.

```bash
#!/bin/bash

cat /etc/bandit_pass/bandit24 > /tmp/tmp.iAuhoiS19S/passwordf
```
- As soon as I saved the file. I changed the file's permissions so that `bandit24` would be able to execute the script.

```bash
chmod a+x /var/spool/bandit24/foo/firstscript.sh
```
- 


## Lessons Learned
I learned about storing command outputs into variables and combining multiple commands with pipes. I also learned how `md5sum` creates hashes the exact inputs affects the resulting hash. Lastly, I realized the importance of understanding commands from the scheduled task's perspective, rather than viewing how I would execute the commands.
