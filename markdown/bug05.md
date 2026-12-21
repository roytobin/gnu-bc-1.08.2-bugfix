##  scanner action code for block comment burned by flex API change regarding input()

In scan.l, the action code for C style block comments tests the return of input() for EOF.
But, EOF (-1) will never be seen because of an API change in flex(1).  See, historically flex's
input() function returned EOF (-1) upon EOF[^1].  But starting with flex 2.6.1, now input()
returns 0 upon EOF.  Note that this makes distinguishing between reading a NUL character
and EOF impossible.

### Reproduce
This command creates a runaway bc process for bc version 1.08.1 and 1.08.2:
```csh
echo C shell pipeline follows
echo '/* unterminated' | (limit cputime 1s; bc)
```

This bug does not exist in GNU bc 1.07 because that version includes the derived file
scan.c which was created with flex 2.5.55.  As of December 2026, Debian has stuck with bc
1.07.1 which was released in April 2017.

In scan.l, the action code for the pattern that matches C style block comments is muddled.
One can see this situation by noting the character test for EOF occurs twice, the test
for newline occurs twice, and the test for asterisk occurs twice.  Duplicated code is a
telltale that the code can be improved.

### unoptimal fix
In this case, the obvious improvement is an approach like this:

```C
        int c, prev = 0;
        while (1)
          {
            c = input();
            /* POSIX & flex 2.6.1+ set input()=0 on EOF;
               older flex used EOF (-1). Check both for
               portable termination across all versions. */
            if (c == 0 || c == EOF)
              {
                fprintf (stderr, "EOF encountered in a comment.\n");
                break;
              }
            if (c == '\n')
              ++line_no;
            else if (prev == '*' && c == '/')
              break;
            prev = c;
          }
```

Note the use of the 'prev' variable to track state.

But in this case, a flex feature can be used to make the resulting scanner smaller,
faster and easy to comprehend at a glance.

### Fix

```flex
  %x COMMENT
  %option noinput
  %%
       /* Handle C style block comments, but don't match the entire block as
	  a single lexeme, for it may be large.  The alternative character-by-character
	  approach using input() encounters the ambiguity of 0 being returned by flex's
	  input() for both NUL and EOF.  Here instead we're using a start condition where
	  the maximum lexeme matched (and discarded) is up to one line in size.  Advantages:
	  fewer lines of flex specification (7 v. 21) and using %option noinput saves a
	  little codespace.
	*/
    "/*"  BEGIN COMMENT;
      <COMMENT>[^*\n]+   /* eat it */
      <COMMENT>"*"       /* consume, eat it */
      <COMMENT>"\n"      ++line_no;
      <COMMENT><<EOF>>   {fprintf(stderr, "EOF encountered in a comment.\n"); BEGIN INITIAL;}
      <COMMENT>"*/"      BEGIN INITIAL;  /* comment concluded nicely; no abrupt EOF */
```

This bug was found by code inspection, not AI.

SEE ALSO
[Flex can't handle EOF in Action, or how to?](https://stackoverflow.com/questions/73767676/flex-cant-handle-eof-in-action-or-how-to)
