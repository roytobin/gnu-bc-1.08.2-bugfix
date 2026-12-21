## overflow of `history` variable does not set to unlimited per diagnostic

The special `history` variable[^1] should be clamped to negative one when an overly large
value is assigned to it.  It takes an int-sized value, not an unlimited precision bc number.
For example, `history = 2^31+99` results in a diagnostic:

>Runtime warning (func=(main), adr=15): history too large, set to unlimited

which is reasonable.  But, the value of the special `history` variable is *not* set to
-1, which is the particular value that means that an "unlimited" number of history lines
are retained.  In fact, the `history` variable is left <ins>entirely</ins> unchanged.
### Reproduce

```
/* bc(1) commands to run */
history = 123
history = 2^31+99
print "history is still ", history, "\n"
```
the result from running the above is not what it should be.  Instead, the result is:
> Runtime warning (func=(main), adr=15): history too large, set to unlimited<br>
> history is still 123

### Fix
The fix is to change the bc(1) code to force the internal `n_history` variable to -1 to
accurately reflect the diagnostic message.

```diff
563c563
<             temp = -1;
---
>             n_history = -1;   /* invariant: n_history shall never be < -1 */
```

This bug was found by code inspection, not AI.
[^1]: when GNU readline or editline capability has been configured.
