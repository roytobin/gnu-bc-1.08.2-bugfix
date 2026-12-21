## read() incorrectly processes A.00 and A.1 as a "single digit" number

### Reproduce
```csh
echo 'read()'  >/tmp/ss.b
echo A.1 | /bin/bc /tmp/ss.b
echo A.1 | /bin/bc

```
Note that 10.1 does not equal 9.1.

Since A.1 is not a single digit number, the "digit" A should not be interpreted as 10
(decimal).  Instead, this token should fall under the documented GNU bc implementation choice:
> For multi-digit numbers, bc changes all input digits greater or equal to ibase to the
> value of ibase-1.

Here, `ibase` is 10, so 9 is the correct numeral for A.

### Fix
The root cause is the muddled code in `push_constant()` that has been mentioned
in a different bug report.

This bug was found by code inspection, not AI.
