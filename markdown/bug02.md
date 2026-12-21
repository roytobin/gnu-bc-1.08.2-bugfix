## failure to process multi-line numbers robustly results in incorrect results

POSIX says that the
> combination of a &lt;backslash&gt; character immediately followed by a
> &lt;newline&gt;...shall be ignored as part of a multi-line NUMBER token.

### Reproduce
In GNU bc, if the combination occurs back-to-back, an erroneous result is returned.
```
/* bc(1) commands to run */
value = 12\
\
34
print "expecting 1234, got ", value, "\n"
```

Note that 12934 does not equal 1234.

The root of the problem is the muddled code in the action for the token NUMBER in the lexer.
That scanner code is attempting to do several transformations within yytext (i.e. in-place)
according to the comments.  But, it fails to adhere correctly to one comment when the leading
zeros of the token are interrupted by a `\\\n` combination.  But worst of all, it fails
to correctly ignore the `\\\n` combination, in general, and it can return an erroneous value.

Granted, back-to-back `\\\n` in a number literal is weird, but POSIX does not say to ignore
the combination only when not immediately preceded by the combination.  It says to ignore
the combination.  Period.

The fix for this bug is not local.  It involves reexamining the contract between different
modules of GNU bc, i.e. data flow analysis.  The fix entirely does away with all the C
string whacking and copying in the action in the scanner.  Instead, the yytext for the
NUMBER lexeme is passed as-matched (unaltered) to the parser.  As simple as possible.

### Fix

```flex
{DIGIT}({DIGIT}|\\\n)*("."({DIGIT}|\\\n)*)?|"."(\\\n)*{DIGIT}({DIGIT}|\\\n)* {
              yylval.s_value = strcopyof(yytext);
              return(NUMBER);
            }
```

The other side of this fix will be in the `load_code()` function, which already processes
character-by-character anyway.   Both `\\` and `\n` must be elided from NUMBER tokens.
Curiously, `load_code()` *already* contains logic to elide the newline character, possibly
a leftover from some earlier version.  The function `load_code()` must now additionally
elide the backslash and remove possible leading zeros.  Finally, `push_b10_const()` needs to
be augmented to ignore a possible trailing radix point.


```diff
==> bc/load.c <==
38a39
> static char remove_zero;  // flag TRUE -> still in the "remove leading zeros" state
172c173,175
<           if (*str == '\n')
---
>           if (*str == '\n'  ||  *str == '\\')  /* remove line continuation characters */
>             str++;
>           else if (*str == '0'  &&  remove_zero)  /* remove leading zeros */
178a182
>                   remove_zero = TRUE;
182a187
>                   {
183a189,190
>                     remove_zero = FALSE;
>                   }
185a193
>                     remove_zero = FALSE;
311a320
>               remove_zero = TRUE;
```

```C
       /* There may be a trailing radix point.  Regardless, consume
           everything up to the colon that terminates this constant. */

        while (inchar != ':')
            inchar = byte(progctr);
```

It is observed that the six levels of indenting in `load_code()` is three too many.  This
code complexity trespass was not addressed.

This bug was found by code inspection, not AI.
