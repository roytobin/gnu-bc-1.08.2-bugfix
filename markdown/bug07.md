## lone radix point makes a strange number in read() and spoils the next number

In the bc(1) REPL, a lone . represents the value of the last number printed.  But when
presented as input to the bc read() function, it causes the subsequent number to be
incorrectly scanned.

### Reproduce
```csh
   echo 'read();read()'              >/tmp/ss.b
   (echo '.';  echo '.765') | /bin/bc /tmp/ss.b
```

Note that . is processed to be .9 and that 765 does not equal .765.

Also:
```csh
   echo 'read();read()'  >/tmp/ss.b
   # In the following line there is only one space between the . and the -
   echo '. -7' | /bin/bc /tmp/ss.b

```

Note that 7 does not equal -7.

### Fix
The root cause of this bug is the same incorrect scanner in `push_constant()` that was mentioned
in a different bug report.  There are at least two ways this input sequence could be
addressed.  One is to have a lone radix point be considered to be 0.0.  Another is to
output a diagnostic of some kind indicating that the input does not represent a number.
Since historically read() has had no scanning diagnostics whatsoever, the former way
was taken.  In either case, interpretation of the *subsequent* well-delimited number should
never be broken.  The fix ensures that the subsequent number is processed correctly.

This bug was found by code inspection, not AI.
