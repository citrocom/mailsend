# Non-ASCII text: umlauts in subject, names, headers and file names

Before, text with umlauts and other non-ASCII characters was written raw into
the mail headers. That violates RFC 5322, and many mail programs showed
garbage (or the mail was rejected). On Windows, the command line arrived in
the ANSI code page, so the text was not even UTF-8.

## What changes

* **Subject** and **sender name** (`-name`) are encoded with RFC 2047
  (`=?UTF-8?B?...?=`) if they contain non-ASCII characters. Plain ASCII is
  unchanged. A sender name with RFC 5322 specials (e.g. `,` or `.`) is
  quoted.
* **Custom headers** (`-H "X-Note: Grüße"`): the value is RFC 2047 encoded if
  needed.
* **Attachment file names** with non-ASCII characters are written twice:
  as RFC 2047 (`name="=?UTF-8?B?...?="`, understood by Outlook and most
  clients) and as RFC 2231 (`filename*=UTF-8''%C3%A4...`, the standard).
* **Attachments**: `charset=` is only written for text types (it was also
  written for PDFs, images etc.); the `name` parameter is written for all
  attachments.
* **UTF-8 detection** of text attachments works (the check used a signed
  `char` and never matched).
* **Windows:**
  * the command line is read as Unicode (`CommandLineToArgvW()`) and
    converted to UTF-8, as is `SMTP_USER_PASS`. Before, umlauts in subject,
    names and passwords arrived in the ANSI code page (e.g. CP1252) although
    the mail declared UTF-8;
  * files with non-ASCII names can be opened (`fopen()` is mapped to
    `_wfopen()` for UTF-8 paths, see `mutils.h`);
  * text typed at the console (prompts, message body from the keyboard) is
    converted from the console code page (e.g. CP850) to UTF-8; redirected
    input (files, pipes) is passed unchanged;
  * console output is set to UTF-8, so verbose output and error messages
    show umlauts correctly.

## Examples

```
mailsend -smtp mail.example.com -f info@example.com -name "Jörg Müller, Vertrieb" \
         -t kunde@example.com -sub "Grüße aus Hilchenbach" \
         -H "X-Abteilung: Geschäftsführung" \
         -M "Hallo" -attach "Prüfbericht März.pdf"
```

Resulting headers (shortened):

```
Subject: =?UTF-8?B?R3LDvMOfZSBhdXMgSGlsY2hlbmJhY2g=?=
From: =?UTF-8?B?SsO2cmcgTcO8bGxlciwgVmVydHJpZWI=?= <info@example.com>
X-Abteilung: =?UTF-8?B?R2VzY2jDpGZ0c2bDvGhydW5n?=
Content-Type: application/pdf; name="=?UTF-8?B?UHLDvGZiZXJpY2h0IE3DpHJ6LnBkZg==?="
Content-Disposition: attachment; filename="=?UTF-8?B?UHLDvGZiZXJpY2h0IE3DpHJ6LnBkZg==?=";
 filename*=UTF-8''Pr%C3%BCfbericht%20M%C3%A4rz.pdf
```

## How to test

```
python3 scripts/tls-test/smtpstub.py 2600 plain - - /tmp/out.txt &
sleep 1
cp README.md "/tmp/Prüfbericht März.txt"
./mailsend -smtp 127.0.0.1 -port 2600 -f a@b.c -t d@e.f \
           -name "Jörg Müller" -sub "Grüße" -H "X-Test: Ärger" \
           -M hello -attach "/tmp/Prüfbericht März.txt" -q
grep -E "D\| (Subject|From|X-Test):" /tmp/out.txt
#   D| Subject: =?UTF-8?B?R3LDvMOfZQ==?=
#   D| From: =?UTF-8?B?SsO2cmcgTcO8bGxlcg==?= <a@b.c>
#   D| X-Test: =?UTF-8?B?w4RyZ2Vy?=
grep -c "filename\*=UTF-8''Pr%C3%BCfbericht%20M%C3%A4rz.txt" /tmp/out.txt   # 1
```

To check the decoding, save the DATA lines as a .eml file and open it in a
mail program, or decode with Python:

```
python3 -c "import email.header as h; print(h.make_header(h.decode_header('=?UTF-8?B?R3LDvMOfZQ==?=')))"
```

On Windows, run the same command in `cmd.exe` (with any console code page) and
check that the umlauts arrive correctly.

---
Contributed by Markus Debus, CITRO Computer, created with the help of the AI
assistant Claude (Anthropic).
