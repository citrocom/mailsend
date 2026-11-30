# Connection handling

This patch changes how mailsend connects to the SMTP server (libmsock).

## What changes

* **All addresses of the host are tried.** A host name can resolve to several
  addresses (e.g. IPv6 and IPv4). Before, mailsend gave up after the first
  address that failed, which typically broke mail delivery on machines with
  IPv6 enabled but without a working IPv6 route. Now every address is tried in
  turn until one connects. Every failed attempt is reported with its reason
  (with `-v`).
* **The real result of a non-blocking connect is checked** (`getsockopt(SO_ERROR)`
  after `select()`). Before, a refused connection could be reported as a
  timeout on Windows, and on some systems as success.
* **One clear reason when nothing connects.** If no address could be
  connected, the reason is: connection refused if any address refused,
  otherwise timeout if any address timed out, otherwise the system's error text
  (e.g. "network unreachable"). Before, the error of the last address was
  reported. The reason is available to the application with
  `msock_connect_failure()` and `msock_connect_failure_detail()`; the next
  patch (error handling) uses it for distinct exit codes.
* **Read and write timeouts also apply to TLS.** `SO_RCVTIMEO`/`SO_SNDTIMEO` are
  set on the connected socket (`msock_set_timeouts()`), so `SSL_read()` and
  `SSL_write()` time out as well. Before, a server that stopped answering
  after the TLS handshake (`-ssl`) made mailsend hang forever.
* **Default read timeout is 10 seconds** (was 5). Some servers need more than
  5 seconds for the reply after DATA (spam and virus checks).
* **Write errors are recorded** (`msock_write_failed()`), so that a connection
  that breaks while the mail is sent can be detected (used by the error
  handling patch).
* All messages of the library go through one function, `msock_msg()`. An
  application can install its own handler with `msock_set_msg_func()` (used
  by the log file patch); without a handler the messages go to stderr as
  before.

Nothing changes on the command line.

## Examples

```
# host with an IPv6 address that does not work and a working IPv4 address:
# before: "Connection ... failed", now the mail is sent via IPv4
mailsend -smtp mail.example.com -port 25 -f a@example.com -t b@example.com \
         -sub test -M "hello" -v

# server that does not answer after the TLS handshake: before mailsend hung,
# now it stops after -read-timeout seconds
mailsend -smtp mail.example.com -port 465 -ssl -read-timeout 15 ...
```

## How to test

All tests run against the stub server from `scripts/tls-test/smtpstub.py`
(it accepts one connection and records the dialog to the output file).

```
# 1. normal delivery still works
python3 scripts/tls-test/smtpstub.py 2600 plain - - /tmp/out1.txt &
sleep 1
./mailsend -smtp 127.0.0.1 -port 2600 -f a@b.c -t d@e.f -sub test -M hello
grep -c "D| hello" /tmp/out1.txt        # 1

# 2. several addresses, the first one is closed: the stub listens on IPv4
#    and IPv6; "localhost" usually resolves to ::1 and 127.0.0.1. Port 2601
#    is not used, so both are refused and ONE clear reason is shown
./mailsend -smtp localhost -port 2601 -f a@b.c -t d@e.f -sub test -M hello -v
#   -> "Error: Connection to localhost:2601 refused (...)"

# 3. connect timeout (needs a firewall rule that drops packets, Linux):
sudo iptables -I INPUT -d 127.0.0.2 -p tcp --dport 2602 -j DROP
./mailsend -smtp 127.0.0.2 -port 2602 -ct 3 -f a@b.c -t d@e.f -sub test -M hi
#   -> "Error: Connection to 127.0.0.2:2602 timed out after 3 seconds"
sudo iptables -D INPUT -d 127.0.0.2 -p tcp --dport 2602 -j DROP
```

---
Contributed by Markus Debus, CITRO Computer, created with the help of the AI
assistant Claude (Anthropic).
