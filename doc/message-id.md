# Message-ID header

mailsend did not write a `Message-ID` header. RFC 5322 (section 3.6.4) says
every message SHOULD have one, and many spam filters penalize mails without
it (e.g. SpamAssassin `MISSING_MID`). Some servers add one, but then it does
not show up in the sender's copy or in the log.

## What changes

* Every mail gets a header of the form
  `Message-ID: <time.random.mailsend@domain>`:
  * `time`: seconds since 1970, hexadecimal
  * `random`: 12 random bytes (24 hex digits) from the OpenSSL random
    generator (`RAND_bytes()`), with a fallback to `rand()` if mailsend is
    built without OpenSSL
  * `domain`: the domain of the sender address (`-f`); if the sender has no
    domain, the `-d` / HELO domain, otherwise "localhost". The sender
    domain is preferred because the HELO domain is often just "localhost".
* If a `Message-ID` is given with `-H`, no second one is added.
* The header is shown in the verbose output and the log file.

## Example

```
mailsend -smtp mail.example.com -f info@example.com -t you@example.com -sub test -M hi
```

```
Message-ID: <6745ab12.3f9c0e8a7b21d4f5e6a7b8c9.mailsend@example.com>
```

Own Message-ID (e.g. to refer to it later):

```
mailsend ... -H "Message-ID: <invoice-2026-0815@example.com>"
```

## How to test

```
python3 scripts/tls-test/smtpstub.py 2600 plain - - /tmp/out.txt &
sleep 1
./mailsend -smtp 127.0.0.1 -port 2600 -f a@example.com -t d@e.f -sub t -M x -q
grep "D| Message-ID:" /tmp/out.txt
#   D| Message-ID: <....mailsend@example.com>

# no duplicate with -H
python3 scripts/tls-test/smtpstub.py 2601 plain - - /tmp/out2.txt &
sleep 1
./mailsend -smtp 127.0.0.1 -port 2601 -f a@example.com -t d@e.f -sub t -M x -q \
           -H "Message-ID: <own@example.com>"
grep -c "D| Message-ID:" /tmp/out2.txt     # 1
grep "D| Message-ID:" /tmp/out2.txt        # D| Message-ID: <own@example.com>
```

---
Contributed by Markus Debus, CITRO Computer, created with the help of the AI
assistant Claude (Anthropic).
