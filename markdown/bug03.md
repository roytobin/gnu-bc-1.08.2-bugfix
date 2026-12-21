## failure to properly remove leading zeros in multi-line numbers

In GNU bc, a single digit numbers always has the value of the "digit" (which could be a
capital letter beyond the A-F of hexadecimal) regardless of the value of `ibase`.  (i.e. A
= 10.)  But, two identical single digit numbers, differing only in how the useless leading
zeros are expressed, results in two *different* interpretations of the same "single digit"
number.

### Reproduce
```
/* bc(1) commands to run */
obase = A
ibase = 4
0000A	# collapses to 'A' and result is decimal 10 per documentation
00\
00A     # collapses to 'A' yet result is *not* 10  (bug)
```
Note that 3 does not equal 10.

### Fix
The cause here, like a different GNU bc bug report explains, is the muddled action code of
the NUMBER token in scan.l.  Instead of removing leading zeros in the scanner, any leading
zeros are removed in `push_constant()` which processes character-by-character already.

```C
  /* Remove leading zeros because special interpretation is done for
     "single digit" numbers.  The historic flex scanner has 000A and A.
     as being single digit because leading zeros and a trailing
     radix point are removed.  */

  while (in_ch == 0)    // digit '0' was preprocessed into an 'int' value of zero.
      in_ch = in_char();

```

As an aside, POSIX says the single-digit interpretation applies only when assigning
to `ibase` or `obase`:
> However, note the exception for single-digit values being
> assigned to ibase and obase themselves

and
> When either ibase or obase is assigned a single digit value from the list in Lexical
> Conventions in bc, the value shall be assumed in hexadecimal.  (For example, ibase=A sets
> to base ten, regardless of the current ibase value.)

Yet contrary to the POSIX specification, GNU bc generalizes this useful semantic element,
quite logically, to any occurrence of a single-digit number anywhere.

This bug was found by code inspection, not AI.
