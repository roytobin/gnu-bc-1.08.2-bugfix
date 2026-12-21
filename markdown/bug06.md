## a trailing radix point causes incorrect result upon read()

The token `A.` should be processed as a single digit number in bc's read() function
just as it is in the REPL.

In the REPL, the token `A.` is a single digit number and has the the value of 10 (decimal)
regardless of what `ibase` is. 

But, as input to bc's read() function, that same token is not scanned as a single digit
number.  Instead, the bizarre result of 10.9 is returned.

### Reproduce 
```csh
    echo 'read()' >/tmp/ss.b
    echo 'A.' | /bin/bc /tmp/ss.b
    echo 'A.' | /bin/bc
```

Note that 10.9 does not equal 10.

### Fix
The root cause of this bug is the incorrect scanner in `push_constant()`.  To fix this, the
bulk of push_constant() was rewritten.  The "if, if, if..." logic that presumes a well-formed
token was replaced with a "for every character, deal with it" logic that knows the outside
world is messy.  A well-formed token *is* a valid assumption when `push_constant()` is
processing tokens that originated from the flex scanner.  But push_constant() also does
double duty in processing tokens from read() via the `input_char()` getter function.
And read() reads from an unwashed stdin (i.e. any ole garbage).

```C
  seen_radix_point = 0;
  whole_digits = 0;
  fract_digits = 0;
  first_ch = 0;
  while(1) {
      if (in_ch == '.') {
          if (seen_radix_point)  // a second radix point is improper
              break;             // so we are done converting this number
          else
              ++seen_radix_point;
      }
      else if (in_ch >= 36)  // If a non-digit, eg. colon
          break;             // then we are done converting this number
      else if (!seen_radix_point) {  // Convert the integer part.
          ++whole_digits;
          if (whole_digits == 1) {
              first_ch = in_ch;  // remember here for possible use in "final work" section
              if (in_ch >= conv_base) in_ch = conv_base - 1;
              bc_int2num(&build, in_ch);
          }
          else {
              if (in_ch >= conv_base) in_ch = conv_base - 1;
              bc_multiply(build, mult, &result, 0);
              bc_int2num(&temp, in_ch);
              bc_add(result, temp, &build, 0);
          }
      }
      else { // Convert the fractional part.
          ++fract_digits;
          if (fract_digits == 1) {
              bc_free_num (&result);
              bc_free_num (&temp);
              divisor = bc_copy_num (_one_);
              result  = bc_copy_num (_zero_);
          }
          if (in_ch >= conv_base) in_ch = conv_base - 1;
          bc_multiply(result, mult, &result, 0);
          bc_int2num (&temp, in_ch);
          bc_add (result, temp, &result, 0);
          bc_multiply (divisor, mult, &divisor, 0);
      }

      in_ch = in_char();  // retrieve the next preprocessed character
  }

  if (whole_digits == 1  &&  fract_digits == 0) // if a single digit number
      bc_int2num(&build, first_ch);   // then use the direct value of the first digit
  else if (fract_digits > 0) {
      bc_divide (result, divisor, &result, fract_digits);
      bc_add (build, result, &build, 0);
      bc_free_num(&divisor);
  }
```

Perhaps an even better fix would be to instantiate a second instance of a flex scanner.
This second scanner would use patterns unique to the syntax of read() which permits an
optional + or - character before the number.  Flex has a --prefix option which appears to
allows two different scanners to coexist in the same program.  This approach was not explored.

This bug was found by code inspection, not AI.
