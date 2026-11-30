# Small fixes found in forks of mailsend

Changes that other people made in their forks of mailsend on GitHub and that
are still useful. They are re-implemented here, not copied.

## What changes

* **`DEFAULT_CHARSET` renamed to `MS_DEFAULT_CHARSET`** (idea from
  llcepick/mailsend). `windows.h` (`wingdi.h`) defines `DEFAULT_CHARSET` as
  the integer 1. Depending on the include order, mailsend's default charset
  could have been set from it. With MinGW the build showed the warning
  "DEFAULT_CHARSET redefined".
* **Typos** in error messages and `-help` (llcepick/mailsend): `-dispostion`
  in `-help` (the option is `-disposition`), "Missing content-dispostion
  value", "Missing image for -embded-image", and some comments.
* **`OpenSSL_version()`** instead of `SSLeay_version()`, which is deprecated
  since OpenSSL 1.1.0 (cotequeiroz/mailsend). Older OpenSSL versions still
  use `SSLeay_version()`.
* **Makefile.in:** `install-bin` and `install-man` depend on `installdirs`,
  "make -j install" failed sometimes because the directories did not exist
  yet (trofi/mailsend).

## How to test

```
# typo fixed in -help
./mailsend -help | grep -c "dispostion"           # 0
./mailsend -help | grep -- "-disposition"

# OpenSSL version still shown
./mailsend -V

# parallel install into a temp directory (a few times)
for i in 1 2 3; do rm -rf /tmp/inst; make -j8 install prefix=/tmp/inst || echo FAIL; done
ls /tmp/inst/bin/mailsend

# MinGW build: no "DEFAULT_CHARSET redefined" warning any more
make -f Makefile.mingw OPENSSL_DIR=/opt/openssl-win64 2>&1 | grep -c DEFAULT_CHARSET   # 0
```

---
Contributed by Markus Debus, CITRO Computer, created with the help of the AI
assistant Claude (Anthropic).
