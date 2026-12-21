## bc spins endlessly if EOF is encountered during read()

### Reproduce
```csh
echo 'read()' >/tmp/ss.b
echo C shell pipeline follows
(limit cputime 1s; /bin/bc /tmp/ss.b </dev/null)
```

The root cause of this bug is that EOF is never checked in `input_char()`.
Anytime the outside world is read one must check for EOF and error conditions.  

### Fix
The fix is to write `input_char()` correctly.  See the change to `input_char()`
described in a different bug report.

### not fixed
In the GNU bc language, there is no way to know if the read() function encountered EOF.
One idea for a semantic change to the language would be for read() to return -1 upon EOF
and additionally set a new special variable `errno` to (for example) EBADFD.  Instead,
the patch to `input_char()` made here will quietly return 0 upon EOF.

This bug was found by code inspection, not AI.
