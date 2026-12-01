# Level 21 -> Level 22

## Objective:

Investigate the scheduled cron job by examining `/etc/cron.d/` for the configuration files to find what commands are being executed automatically.

## Key Concepts & Commands:
- `cron`: 
- `cron tab`:
- `cron job`:
- `shell script`:

## Investigation & Troubleshooting 
- To start, needed to understand the client-server communication, where clients requests data or services and servers listen for, process, and respond to those requests.
- The analogy that clicked for me was a phone call. For example, a client is like someone that initiates a call while the server is like someone waiting by their phone for somebody to call. After they establish a connection, either side can communicate with each other. However, if the client tries calling and there is no receiver, the call won't pickup.
- So, created a listening server using `nc -l` on `localhost` with a specified port (chose 12345).

```bash
nc -l localhost 12345
```
- This command waits to receive a connection. This differs from the `bandit14` solution where Netcat acted as the client and initiated the connection instead.
- Next, in a separate terminal, logged in as `bandit20`, and created a client connection using `suconnect` on the same port.

```bash
./suconnect 12345
```
- Once both sides established a connection, sent the current `bandit20` password through the Netcat listener. `suconnect` verified the password and in return, retrieved the password for the next level since it has SetUID enabled and is owned by `bandit21`.
   

## Lessons Learned
I learned how to establish a connection from both the client and server sides using Netcat. This helped deepen my understanding of client-server communication, where the client initiates the connection and the server waits to receive a connection. This level also reinforced my understanding of SetUID permissions. Since `suconnect` has `bandit21` privileges, it can access and transmit resources that `bandit20` normally wouldn't be able to access.
