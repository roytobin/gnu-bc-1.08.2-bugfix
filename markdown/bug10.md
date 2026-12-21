## read() fails to read number that contains back-to-back line continuations

### Reproduce
Create test case to demonstrate the bug
```csh
echo 'read()'   >/tmp/ss.b
(echo '12\';  echo '\';  echo '45') | /bin/bc /tmp/ss.b
```

Note that 12 does not equal 1245.

The root cause is the faulty state machine in `input_char()`.  It needs to be rewritten.

### Fix
```C
  /* "6. The combination of a <backslash> character immediately followed
     by a <newline>...shall be ignored as part of a multi-line NUMBER token."
  */
  while (1) {
      in_ch = getchar();

      /* Check for a \ quoted newline. */
      if (in_ch == '\\') {
          int peek = getchar();
          if (peek == '\n') {
              out_col = 0;  /* Saw a new line */
              continue;
          }
          else if (peek == EOF)  // never ungetc a EOF
              ;
          else
              ungetc(peek, stdin);

          /* Two choices:  Allow loop to to break with backslash (sitting in in_ch)
             as a genuine character of the stream or continue the loop to read the
             next character which means that non-line continuation backslashes are
             silently elided as if they never existed in the stream.  The later
             behavior is historic GNU bc although a strict interpretation of POSIX
             would have backslash be a number delimiter since backslash is not a
             legal character for a NUMBER token.
            */
          int strict_POSIX = FALSE;
          if (strict_POSIX)
              ;
          else
              continue;
      }
      break;
  }
```
```diff
597c630
<   if (in_ch == '~')
---
>   if (in_ch == EOF  ||  in_ch == '~')

```
This bug was found by code inspection, not AI.
