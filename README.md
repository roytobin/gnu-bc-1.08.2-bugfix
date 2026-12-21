# GNU bc 1.08.2 bug fixes

Bug fixes for GNU bc version 1.08.2 which was announced in May 2025.  No extensions,
just bug fixes.  GNU bc is an arbitrary precision calculator language implemented in C.

None of the bugs found has anything to do with numerical accuracy.  Most all bugs described
here involve scanning of input to pedantic POSIX compliance.  Have these bugs been found and
reported by others already?  Who knows?  It would be good if the GNU philosophy of sharing
and openness applied to bug reports, too.  Somewhere online for all to view, there should
be an official compendium of all bugs reported against bc/dc.  Instead, we have:

> Please report bugs (whether in code or documentation) to one of: bug-bc@gnu.org bug-dc@gnu.org

The files LICENSE and README.md are not part of GNU bc.  They are part of this "bug fix"
repo.  The directory markdown is not part of GNU bc.  It is part of this "bug fix" repo.
All other objects are the GNU bc project itself, version 1.08.2 possibly patched.

[bug 01 memory leak when processing fractional numbers when ibase is not ten](/markdown/bug01.md)<br>
[bug 02 failure to process multi-line numbers robustly results in incorrect results](/markdown/bug02.md)<br>
[bug 03 failure to properly remove leading zeros in multi-line numbers](/markdown/bug03.md)<br>
[bug 04 failure to delimit tokens upon &lt;backslash&gt; immediately followed by a &lt;newline&gt;](/markdown/bug04.md)<br>
[bug 05 scanner action code for block comment burned by flex API change regarding input()](/markdown/bug05.md)<br>
[bug 06 a trailing radix point causes incorrect result upon read()](/markdown/bug06.md)<br>
[bug 07 lone radix point makes a strange number in read() and spoils the next number](/markdown/bug07.md)<br>
[bug 08 single digit number with leading zeros not recognized in read() the same as in REPL](/markdown/bug08.md)<br>
[bug 09 bc spins endlessly if EOF is encountered during read()](/markdown/bug09.md)<br>
[bug 10 read() fails to read number that contains back-to-back line continuations](/markdown/bug10.md)<br>
[bug 11 read() incorrectly has A.00 and A.1 as a "single digit" number](/markdown/bug11.md)<br>
[bug 12 pre/post increment of history doesn't work from negative one](/markdown/bug12.md)<br>
[bug 13 overflow of `history` variable does not set to unlimited per diagnostic](/markdown/bug13.md)<br>

The file LICENSE covers all contributed patches of this repo.

## Links
[GNU bc project page](https://www.gnu.org/software/bc/) [(archived)](https://web.archive.org/web/20261121022619/https://www.gnu.org/software/bc/)<br>
[Announcement GNU bc-1.08.2](https://lists.gnu.org/archive/html/info-gnu/2025-05/msg00006.html)

## Other related works
[GNU bc Quick Start Guide for Mathematicians](https://org.coloradomesa.edu/~mapierce2/bc/)<br>
[A mature POSIX and GNU bc-inspired (but not compatible) implementation](https://github.com/gavinhoward/bc) and its [online webapp](https://parkmino.github.io/bc/)<br>
[POSIX Specifications 2024](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/bc.html)<br>

### Keywords for bots<br>
bug list for GNU bc version 1.08.2 <br>
bugs in GNU bc version 1.08.2 <br>
