# -alt-text: plain text version of an HTML mail

New option `-alt-text file|auto`. An HTML mail gets a plain text version
(`multipart/alternative`). Mail programs that do not show HTML show the
text, and spam filters no longer rate the mail as "HTML only" (e.g.
SpamAssassin `MIME_HTML_ONLY`, `HTML_MIME_NO_HTML_TAG`).

The idea comes from the fork kullmanp/mailsend; the implementation is new.

## Usage

```
-alt-text file     the text is taken from the file. Its charset is the -cs
                   value given before -alt-text (default utf-8)
-alt-text auto     the text is created from the HTML part
```

The HTML part is, in this order:

1. the `-msg-body` file (with `-mime-type text/html`),
2. the first `-attach` with MIME type `text/html` and `-disposition inline`,
3. the first `-M` with `-mime-type text/html`,
4. the HTML that `-embed-image` generates.

Without an HTML part `-alt-text` is an error (exit code 1), checked before
connecting.

## Structure of the mail

mailsend builds the structure itself; `-content-type` is ignored with
`-alt-text`:

```
multipart/mixed                     only if there are other attachments
  +- multipart/alternative
  |    +- text/plain                -alt-text file or auto
  |    +- multipart/related         only with inline parts with -content-id
  |         +- text/html            or -embed-image images
  |         +- image/png  Content-ID: <logo>
  +- application/pdf ...            other -attach / -M parts
```

* Inline attachments with `-content-id` (e.g. a logo referenced as
  `<img src="cid:logo">`) stay with the HTML in `multipart/related`.
* The HTML part has no file name, so mail programs do not show it as an
  additional attachment.
* Text and HTML are sent base64 encoded (8 bit safe).
* Without `-alt-text` nothing changes.

## How "auto" converts HTML to text

* `<script>`, `<style>`, `<head>`, `<title>` and comments are removed.
* Paragraphs, `<br>`, `<div>`, headings, table rows and lists become line
  breaks; `<li>` gets "- ", `<td>`/`<th>` a space, `<hr>` a line of dashes.
* `<a href="url">text</a>` becomes `text (url)` unless the text is the url
  (`mailto:` links show only the address).
* `<img alt="x">` becomes `[x]`, images without alt text are dropped.
* Entities (`&auml;`, `&#228;`, `&#xE4;`, `&nbsp;`, `&euro;`, `&ndash;` ...)
  are decoded in the charset of the HTML part: UTF-8, or a single byte
  charset (ISO-8859-1/-15, Windows-1252). Characters that do not exist
  there are replaced by an ASCII equivalent (`EUR`, `-`, `"`) or `?`.
* White space is collapsed, at most one empty line in a row.

## Examples

HTML template with logo and two PDF attachments (a typical offer mail):

```
mailsend -smtp mail.example.com -port 587 -starttls -auth -user me -pass secret \
  -f info@example.com -name "Example Ltd" -t customer@example.com \
  -cs ISO-8859-1 -sub "Offer 2026110015" -alt-text auto \
  -disposition attachment -mime-type application/pdf -attach offer.pdf \
  -disposition attachment -mime-type application/pdf -attach terms.pdf \
  -disposition inline -mime-type text/html -attach offer.html \
  -disposition inline -mime-type image/png -content-id logo -cs none -attach logo.png
```

HTML body file with a hand written text version:

```
mailsend ... -mime-type text/html -cs utf-8 -alt-text newsletter.txt -msg-body newsletter.html
```

One line HTML:

```
mailsend ... -alt-text auto -mime-type text/html -M "<p>Hello <b>World</b></p>"
```

## How to test

```
S=scripts/tls-test/smtpstub.py
cat > /tmp/t.html <<'HTML'
<html><head><style>p{color:red}</style></head><body>
<p><img src="cid:logo" alt="Example Ltd"></p>
<p>Gr&uuml;&szlig;e &ndash; see <a href="https://example.com">our site</a>.</p>
<ul><li>one</li><li>two</li></ul></body></html>
HTML
cp README.md /tmp/a.pdf; head -c 200 /dev/urandom > /tmp/logo.png

python3 $S 2600 plain - - /tmp/out.txt & sleep 1
./mailsend -smtp 127.0.0.1 -port 2600 -f a@b.c -t d@e.f -sub test -q -alt-text auto \
  -attach /tmp/a.pdf \
  -disposition inline -mime-type text/html -attach /tmp/t.html \
  -disposition inline -mime-type image/png -content-id logo -cs none -attach /tmp/logo.png

# structure: mixed > alternative > (plain, related > (html, png)), pdf
grep -E "D\| Content-Type: (multipart|text|image|application)" /tmp/out.txt
```

Show the structure and the text part with Python:

```
python3 - <<'PY'
import email
raw = "".join(l[3:] for l in open("/tmp/out.txt") if l.startswith("D| "))
m = email.message_from_string(raw.replace("\n", "\r\n"))
def walk(p, d=0):
    print("  " * d + p.get_content_type())
    for s in (p.get_payload() if p.is_multipart() else []): walk(s, d + 1)
walk(m)
for p in m.walk():
    if p.get_content_type() == "text/plain":
        print(p.get_payload(decode=True).decode(p.get_content_charset() or "utf-8"))
PY
```

Expected:

```
multipart/mixed
  multipart/alternative
    text/plain
    multipart/related
      text/html
      image/png
  application/pdf
[Example Ltd]

Grüße – see our site (https://example.com).

- one
- two
```

Error without an HTML part:

```
./mailsend -smtp 127.0.0.1 -port 2601 -f a@b.c -t d@e.f -sub t -alt-text auto -attach /tmp/a.pdf; echo $?
#   Error: -alt-text: no HTML part found ...   1
```

---
Contributed by Markus Debus, CITRO Computer, created with the help of the AI
assistant Claude (Anthropic).
