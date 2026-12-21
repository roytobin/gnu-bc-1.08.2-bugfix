## failure to delimit tokens upon &lt;backslash&gt; immediately followed by a &lt;newline&gt;

### Reproduce
This input is not scanned correctly, and bc gives a false diagnostic of 'syntax error'
```
/* bc(1) command to run */
12\
+34
```

POSIX says:
> The combination of a &lt;backslash&gt; character immediately followed by a &lt;newline&gt;
> shall have no effect other than to delimit lexical tokens with the following exceptions:
> (none apply here)

Instead the tokens '12' and '+' should be delimited.  The correct response from bc(1) is 46.

### Fix
This bug stems from the muddled code in the action for the NUMBER token
that was described in a different bug report.

This bug was found by code inspection, not AI.
