# Level 15 -> Level 16: Establishing an SSL Connection

## Objective:
Retrieve the password for the next level by submitting the password of the current level to port 30001 on localhost using SSL/TLS encryption.

## Key Concepts & Commands:
- `openssl s_client -connect localhost:30001`: Establishes an SSL/TLS connection to a service listening on port 30001 of the local machine.

## Investigation & Troubleshooting 
- Since the service requires an SSL/TLS connection, Netcat or Telnet will not work for this level.
- Instead, used `openssl s_client` which supports SSL/TLS connections and used the `-connect` option to specify the server and the port to connect to.

```bash
openssl s_client -connectlocalhost:30001
```
- After establishing the connection, submitted the current level's password to the service, which returned the password for the next level.

## Lessons Learned
I learned how to establish an encrypted connection to a network service using SSL/TLS with OpenSSL, which is a more secured version of the basic TCP connection using Netcat.
