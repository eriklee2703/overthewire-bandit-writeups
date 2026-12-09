# Level 16 -> Level 17: Scanning Ports and Identifying Services

## Objective:
Retrieve the credentials of the next level by submitting the password of the current level to a port on localhost in the range 31000 to 32000. Identify which of these ports have a server listening on them. Then find out which of those speak SSL/TLS and which don’t. There is only one server that will give the next credentials, the others will simply send back to you whatever you send to it.

## Key Concepts & Commands:
- `nmap`: A network scanning tool used to discover devices, identify open ports, and discover services running on a network.
- `nmap -sV -p 31000-32000`: Scans ports from 31000 to 32000 and identifies the services/versions running on open ports.
- `-nocommands`: This option prevents OpenSSL from interpreting input as a command.

## Investigation & Troubleshooting 
- Used Nmap to discover open ports ranging from 31000 to 32000.

```bash
nmap -sV -p 31000-32000

PORT      STATE SERVICE     VERSION
31046/tcp open  echo
31518/tcp open  ssl/echo
31691/tcp open  echo
31790/tcp open  ssl/unknown
31960/tcp open  echo
```
- The `-sV` option enables the service/version detection, while `-p` specifies which ports to scan.
- Tested both port 31691 and 31790 since each server supports SSL/TLS.
- Port 31518 was ruled since it simply returned the input sent out.
- Initially, when connecting to port 31790, received nothing after submitting the current password other than a `KEYUPDATE` message.
- Discovered certain input can be interpreted as interactive commands rather then sending  it directly to the server. So, used the `-nocommands` option to prevent OpenSSL from interpreting input as a command (`-quiet, and -ign_eof` are also valid options).

```bash
openssl s_client -connect localhost:31790 -nocommands
```
- The service returned an OpenSSh private key. Created a local file using `nano`, pasted the private key, and changed its restrictions using `chmod 600` to access the next level.

## Lessons Learned
I learned to use an Nmap scan to identify open ports and services. I also learned how OpenSSH handles interactive commands and how to prevent it from interpreting input as commands with the `-nocommands` option.
