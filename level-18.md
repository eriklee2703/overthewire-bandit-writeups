# Level 17 -> Level 18: Comparing Files with `diff`
## Objective:
Within the home directory, you must find the only line that has changed between two nearly identical files, `passwords.old` and `passwords.new`. The only line that has been changed is the password used for the next level. The level description says that after solving this level, you should see a message that says "Byebye!" when attempting to connect to `bandit18`.

## Key Concepts & Commands:
- `diff`: Compares two files line by line.

## Investigation & Troubleshooting 
- The contents of both files looked identical when displayed normally.
- Used the `diff` command to identify the single line that differed.

```bash
diff passwords.old passwords.new
```
- After retrieving the password, exited out of the current session and attempted to reconnect using the `bandit18` username and the new password to move on to the next level.
- This time, the server returned a "Byebye!" message before disconnecting from the `bandit18` session.

## Lessons Learned
I learned to identify differing contents between two files using the `diff` command. I also looked into different options for the `diff` command such as `-y` which displays the output in two columns and the `-w` which ignores whitespace differences.
