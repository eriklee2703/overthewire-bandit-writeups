# Level 24 -> Level 25: Automating PIN Brute Force with Bash

## Objective:

A daemon is listening on port 30002 and requires the `bandit24` password along with a secret 4-digit PIN to provide the `bandit25` password. Since the PIN is unknown, you need to try all 10,000 possible combinations using brute force. The good thing is that you can send all the attempts through a single connection instead of creating a new connection for each one.

## Key Concepts & Commands:
- `>`: Redirects Netcat's output into a file so the daemon's responses can be reviewed.
- `>>`: Appends each password and PIN combination to a file without overwriting previous entries.
- `{0000..9999}`: Generates all 10,000 possible four-digit PINs, including leading zeros.
- `wc -l`: Counts the number of lines that in a file.
- `$i`: Retrieves the value stored in the variable i instead of treating i as ordinary text.

## Investigation & Troubleshooting 
- To start, I needed to create a script that would iterate 10,000 times and print the `bandit24` password and a 4-digit PIN using the variable `i`.
- I first created a temporary directory with `mktemp -d` so that I could work with the script and its output files in a location where I had permission to write.
- Within the directory, I created a script using `nano`to outline how I wanted it to function.
- One thing I had to keep in mind was creating a range that maintaining 4-digits every PIN. Normally, a list would display numbers as 0, 1, 2, 3,... and so one, rather than keeping leading zeros.
- I used `{0000..9999}` to generate the PINS while maintaining the four-digit format.
- Next, I needed to save each password and PIN combination to a file. I used `>>` so each iteration would append a new attempt instead of overwriting the previous one.
- The script saved all 10,000 combinations into possibilities.txt.

```bash
#!/bin/bash

for i in {0000..9999}
do
  echo bandit24password $i >> possibilities.txt
done
```
After creating the script, I executed it using `bash` and checked that produced the correct number of attempts with `wc -l`.

```bash
bash bruteforce.sh
wc -l possibilities.txt

10000 possibilities.txt
```
- To send `possibilities.txt` to the daemon, I used a pipe to pass the file's contents into Netcat as input. This allowed me to send all the attempts through the same connection.
- Once Netcat processed the attempts, I redirected its output into another file named `results.txt` so I could review the daemon's responses.

```bash
cat possibilities.txt | nc localhost 30002 > results.txt
```
- After reviewing `results.txt` file, I found the password needed to move to the next level.

## Lessons Learned
- I learned to create a brute-force script that automates 10,000 password attempts in just a few seconds. I also learned the difference between appending output to a file with `>>` and overwriting a file with `>`. I got more practice using Bash loops, variables, pipes, and redirection to automate a task, rather than manually entering each attempt.
