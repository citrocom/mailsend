# Log file (-log)

Before, `-log file` only recorded what was also shown with `-v`, many errors
were not logged at all (they went only to stderr), the file was opened only
when `-log` appeared on the command line, and a crash left no trace. This
patch makes the log file useful for unattended use (scheduled tasks,
scripts).

## What changes

* `-log` always records the **complete SMTP dialog**, independent of `-v`
  and `-q`. `-v` and `-q` only control the console output. Credentials stay
  masked.
* **All error messages** are written to the log file as well (before, e.g.
  "Could not find host", socket errors and timeouts only went to stderr).
  Messages of libmsock reach the log through `msock_set_msg_func()`.
* The log file is opened **before** all other options are parsed, so errors
  in options are logged too.
* **First line** with version and command line (the password is masked),
  **last line** `Finished, exit code N` - with the reason for codes 2, 7 and
  8, e.g. `Finished, exit code 7 (host name could not be resolved (DNS))`. If
  the last line is missing, mailsend crashed or was killed.
* **Crash and abort handlers** write a last line: on Windows an unhandled
  exception (with code and address), Ctrl+C, closed console window, logoff
  and shutdown; on Unix SIGSEGV, SIGBUS, SIGFPE, SIGILL, SIGABRT, SIGINT,
  SIGTERM and SIGHUP.
* Every log line is flushed immediately, so the log is complete up to a
  crash.
* Certificate information (`-ssl`, `-starttls`) is logged.
* Error messages with parameters are written correctly to the log (the
  `va_list` was used twice).

## Example

```
mailsend -smtp mail.example.com -port 587 -starttls -auth -user me -pass secret \
         -f me@example.com -t you@example.com -sub test -M hello \
         -log C:\Logs\mailsend.log -q
```

Log file (shortened):

```
30-Nov-2026 09:35:02.698: ----- mailsend v1.20 started -----
30-Nov-2026 09:35:02.698: Command line: mailsend -smtp mail.example.com ... -pass ***** ... -log C:\Logs\mailsend.log -q
30-Nov-2026 09:35:02.698: Connecting to mail.example.com:587
30-Nov-2026 09:35:02.699: [S] 220 mail.example.com ESMTP
30-Nov-2026 09:35:02.699: [C] EHLO localhost
...
30-Nov-2026 09:35:02.699: [C] AUTH PLAIN <credentials hidden>
30-Nov-2026 09:35:02.699: [S] 235 ok
30-Nov-2026 09:35:02.699: [C] MAIL FROM:<me@example.com>
...
30-Nov-2026 09:35:02.699: [C] .
30-Nov-2026 09:35:02.743: [S] 250 queued
30-Nov-2026 09:35:02.743: [C] QUIT
30-Nov-2026 09:35:02.743: [S] 221 bye
30-Nov-2026 09:35:02.743: Finished, exit code 0
```

With an error:

```
30-Nov-2026 09:35:02.774: Error: Could not find host "mail.example.con" (DNS: Name or service not known)
30-Nov-2026 09:35:02.774: Error: Could not connect to SMTP server "mail.example.con" at port 587: host name could not be resolved (DNS)
30-Nov-2026 09:35:02.774: Could not send mail
30-Nov-2026 09:35:02.774: Finished, exit code 7 (host name could not be resolved (DNS))
```

## How to test

```
# 1. complete dialog without -v, password masked, last line
python3 scripts/tls-test/smtpstub.py 2600 plain - - /tmp/out.txt &
sleep 1
rm -f /tmp/ms.log
./mailsend -smtp 127.0.0.1 -port 2600 -f a@b.c -t d@e.f -sub test -M hello \
           -auth-plain -user u -pass secret -log /tmp/ms.log -q
grep -c "RCPT TO" /tmp/ms.log                # 1
grep -c "secret" /tmp/ms.log                 # 0
tail -1 /tmp/ms.log                          # ...: Finished, exit code 0

# 2. error with reason
./mailsend -smtp does-not-exist.invalid -f a@b.c -t d@e.f -sub t -M x \
           -log /tmp/ms.log -q
tail -3 /tmp/ms.log
#   ...: Error: Could not connect to SMTP server ... (DNS)
#   ...: Could not send mail
#   ...: Finished, exit code 7 (host name could not be resolved (DNS))

# 3. error in the options is logged although -log comes last
./mailsend -no-such-option -log /tmp/ms.log; tail -2 /tmp/ms.log

# 4. abort: the stub does not answer while mailsend waits in -read-timeout;
#    kill mailsend
python3 -c "import socket,time;s=socket.socket();s.setsockopt(socket.SOL_SOCKET,socket.SO_REUSEADDR,1);s.bind(('127.0.0.1',2601));s.listen(1);c,_=s.accept();time.sleep(30)" &
sleep 1
./mailsend -smtp 127.0.0.1 -port 2601 -f a@b.c -t d@e.f -sub t -M x \
           -read-timeout 20 -log /tmp/ms.log -q &
MS=$!; sleep 2; kill $MS
sleep 1; tail -1 /tmp/ms.log                 # ...: Finished abnormally (aborted)
```

---
Contributed by Markus Debus, CITRO Computer, created with the help of the AI
assistant Claude (Anthropic).
