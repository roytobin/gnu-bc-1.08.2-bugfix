## single digit number with leading zeros not recognized in read() the same as in REPL

In the GNU bc(1) REPL, the token `000A` is a single digit number which has the value 10 (decimal)
regardless of `ibase`.  This is because leading zeros are ignored, which is reasonable.
However, when the same token is input to the read() function,

### Reproduce
```csh
    echo 'read()'         >/tmp/ss.b
    echo '000A'  | /bin/bc /tmp/ss.b
    echo '000A'  | /bin/bc
```

Note that 9 does not equal 10.

### Fix
The root cause of this bug is the same incorrect scanner in `push_constant()` that
was mentioned in a different bug report.

This bug was found by code inspection, not AI.
