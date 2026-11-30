# Format string checks by the compiler

v1.20 fixed a format string vulnerability: user text (subject, addresses,
headers) was passed as the format string to `showVerbose()`. To catch such
mistakes at compile time, the printf-like functions of mailsend are declared
with the `format(printf)` attribute (gcc and clang; other compilers ignore
it):

* `errorMsg()`, `showVerbose()`, `print_info()`, `write_log()`, `log_stderr()`

A call like `showVerbose(buf)` now gives the warning "format not a string
literal and no format arguments" (`-Wformat-security`, enabled by `-Wall`
with most distributions), wrong argument types give `-Wformat` warnings.

No change in behaviour.

## How to test

```
make clean; make 2>&1 | grep -E "Wformat-security|Wformat=" ; echo "(no output = ok)"

# the check works: add a bad call and compile
echo 'void ms_format_test(char *b) { showVerbose(b); }' >> utils.c
make 2>&1 | grep "format not a string literal"
git checkout utils.c
```

---
Contributed by Markus Debus, CITRO Computer, created with the help of the AI
assistant Claude (Anthropic).
