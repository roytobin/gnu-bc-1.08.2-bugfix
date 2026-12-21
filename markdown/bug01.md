## memory leak when processing fractional numbers when `ibase` is not ten

### Reproduce
Create a script `generate.sh` to generate endless stimulus to stdout
```sh
echo 'ibase=9'
od  -t u4 /dev/urandom | perl -pe 's/\s+(\d)/\n.\1/g'
```

Now feed this into the implementation under test

```csh
echo C shell pipeline follows
sh generate.sh | (limit vmemoryuse 64mb; /bin/bc) | wc
```

One might observe:
> Fatal error: Out of memory for malloc. <br>
>   998059  998059 10934862

after about 5 seconds on 2.8 GHz Intel i5.

### Fix
The root cause is the failure to `bc_free_num(&divisor)` in `push_constant()`.

```diff
==> bc/execute.c <==
683a684
>       bc_free_num(&divisor);
```

One might argue a secondary cause of this bug is the lack of symmetry between the bc number
allocation and freeing functions.  In lib/number.c, one finds `bc_free_num()` which is perfectly
clear.  But where is her partner, bc_alloc_num()?  Is it `bc_new_num()` or is it `bc_init_num()`
or both?  Not clear.  Furthermore, `bc_int2num()`, a seeming *conversion* function, will do
a free and an allocation (both!) under-the-hood as a side effect.  The situation is not
easy to follow, and makes visually pairing allocs with frees difficult.  Such a design
results in dynamic memory bugs like this one even after 30 years.

This bug was found by code inspection, not AI.
