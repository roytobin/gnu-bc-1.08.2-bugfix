## pre/post increment of `history` doesn't work from negative one

The GNU bc syntax `++history` or `history++` should increment the special `history` variable[^1].

### Reproduce
```
/* bc(1) commands to run */
history = -1
++history
```
the result is not what it should be:
>Runtime warning (func=(main), adr=2): history set to unlimited

Instead, it should increment the `history` variable from -1 to zero, which means the
history feature is disabled.  And there is no reason to generate any runtime warning.

### Fix
The fix to the bc(1) code involves removing what is suspected to be a cut-n-paste error
from the pre/post decrement case.

```diff
802c802,808
<       if (n_history > 0)
---
>
>       /* The invariant is:  n_history shall never be less than -1.
>          Thus, an increment here must result in n_history > -1.
>          This check is paranoia.
>       */
>       if (n_history < 0)  /* if invariant was somehow violated... */
>         n_history = 0;    /* clamp to zero */
804,809d809
<       else
<       {
<         n_history = -1;
<         rt_warn ("history set to unlimited");
<         UNLIMIT_HISTORY;
<       }
```

This bug was found by code inspection, not AI.
[^1]: when GNU readline or editline capability has been configured.
