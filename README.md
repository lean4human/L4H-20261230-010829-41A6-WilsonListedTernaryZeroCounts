# Wilson’s listed missing ternary zero counts

## Original statement

Does the zero count of every power of two avoid all of the following forty-four values? $115, 124, 139, 243, 367, 445, 783, 914, 958, 1095, 1112, 1200, 1239, 1312, 1487, 1752, 1902, 2013, 2504, 2583, 2620, 2697, 2725, 2754, 2881, 3015, 3365, 3443, 3612, 3673, 3980, 3984, 4002, 4105, 4184, 4212, 4315, 4343, 4394, 4477, 4516, 4862, 4918, 5100$

## Source or original work

David W. Wilson posed both conjectures in the OEIS entry. Antti Karttunen edited the comments. Yagub N. Aliyev proved that long zero blocks occur, which gives unbounded attained counts. Xuyi Ren and Christian Roettger computed digit statistics through one million exponents.

## Definitions and assumptions

For a nonnegative integer $n$, count the zeros in the ordinary base-three expansion of $2^n$, without leading zeros. The expansion of $2^0$ is the single digit $1$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Missing counts of zero digits in the ternary expansions of powers of two

https://raw.githubusercontent.com/oeis/oeisdata/72c53dd50967ac7166f7d31bf79be95174ec5bc6/seq/A036/A036462.seq

Paper 6b341b72c83c33050539b5a1 / 3 / root

SHA-256: ff549f139ea86adb5957f2413d79bb695b9feff6298611b5cc3cb9effe167148

OEIS A036462, revision 27, lines 2 through 5 and line 6, Conjecture 1

Conjecture 1: Sequence A104320 never obtains the values in this sequence
