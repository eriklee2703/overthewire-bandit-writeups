# Level 25 -> Level 26: Escaping a Restricted Shell with Vim

## Objective

Investigate why the `bandit26` account uses a different shell instead of `/bin/bash`, figure out how that shell works, and find a way to break out of it to access a regular shell.

## Key Concepts & Commands:
- `TERM`: Tells terminal-based programs what terminal capabilities to expect.
- `exec`: Replaces the current shell with a specified program.
- `more`: Displays text one screen at a time.
- `vi`: A text-editor that also allows users to execute commands.
- `v`: An interactive command inside `more` that opens a text editor.
- `:set shell=/bin/bash`: Changes Vim's shell option to use Bash.
- `:sh`: A Vim command that launches an interactive shell.

## Investigation & Troubleshooting 
- Initially, this level looked straightforward since `bandit25` listed a `bandit26.sshkey` file. So, I copied its contents a local file on my Mac and attempted to log in to `bandit26`, similar to what I did for `bandit17`. However, this time I was immediately disconnected me from the server. This prompted me to figure out what was wrong with the shell.
- To find what type of shell `bandit26` was using, I inspected the `etc/passwd` file. directory. This file contains account information for local users, including their login shells.

```bash
cat /etc/passwd
...
bandit24:x:11024:11024:bandit level 24:/home/bandit24:/bin/bash
bandit25:x:11025:11025:bandit level 25:/home/bandit25:/bin/bash
bandit26:x:11026:11026:bandit level 26:/home/bandit26:/usr/bin/showtext
bandit27:x:11027:11027:bandit level 27:/home/bandit27:/bin/bash
```
- I noticed that `bandit26` did not use `bash` like other accounts. Instead, its login shell `/usr/bin/showtext`.
- Curious as to what kind of program `showtext` ran, I inspected its contents.

```bash
cat /usr/bin/showtext
#!/bin/sh

export TERM=linux

exec more ~/text.txt
exit 0
```
- The main line to focus on was `exec more ~/text.txt`. The `exec` command replaces the current shell process with the `more` program, which displays text one screen at a time. This explained why I was being disconnected instead of receiving a normal `bash` prompt.
- I also noticed that the script sets `TERM=linux`. This environment variable tells terminal-based programs what terminal capabilities to expect. Programs like `more` use this information to interact with the terminal correctly.
- Since `more` was being used as the login shell, I needed to find a way to access its interactive features. I discovered that pressing `v` while using `more` opens a text editor called `vi`. Similar to `nano`, `vi` enables users to manually edit files. However, it also enables users to execute commands and launch a shell without completely exiting the editor.
- To get `more` to display its interactive interface, I had to resize my terminal window and make it smaller. Once the more interface appeared, I pressed `v` to open the text editor.
- Before continuing, I familiarized myself with some basic Vim commands. Pressing `i` enters insert mode so that I can edit text, while `esc` exits insert mode and returns to normal mode. I also learned commands such as `:wq` saves changes and exits the editor. In Vim, `:` is used to enter command-line mode to execute editor commands.
- After exploring Vim, I found the `shell option` in its documentation. It determines which shell Vim uses when launching external commands. I then used `:sh` to launch an interactive Bash session.

```bash
:set sh=/bin/bash
:sh
```
- This gave me access to the regular shell as `bandit26`.

## Lessons Learned
Some takeaways I gained from this lab was learning how the shell acts as the translator between the operating system to the user. I now understand different programs can be used as login shells and learned how to break out of a restricted environment using the interactive text editor, `vi`. I also familiarized myself with Vim and some of its basic interactive commands such as `i`, `esc`, `:wq`, `:q`, and `v`.
