# Erdős Problem #218: rises, ties and falls of consecutive prime gaps up to 10^13

With d_n = p_{n+1} − p_n, Erdős #218 asks whether d_{n+1} ≥ d_n and d_{n+1} ≤ d_n each hold for a set of n of
density 1/2, and whether d_n = d_{n+1} infinitely often. This is finite data only: it says nothing about the densities.

As in erdosproblemaday.com's report (/report/218) and in our verified table to 10^12 (submission h5tq3m,
backlands420/erdos-218-gap-rises-falls), for x a power of 10 count the indices n with p_n ≤ x:
G = #{d_{n+1} > d_n}, E = #{d_{n+1} = d_n}, L = #{d_{n+1} < d_n}, so π(x) = G + E + L.

**Result: the exact table extended from 10^12 to 10^13.**

| x | π(x) | G (rises) | E (ties) | L (falls) | (G+E)/π | (L+E)/π | G − L |
|---|---|---|---|---|---|---|---|
| 10^12 | 37,607,912,018 | 18,425,853,409 | 756,279,950 | 18,425,778,659 | 0.510055792244 | 0.510053804631 | +74,750 |
| 10^13 | 346,065,536,839 | 169,797,802,340 | 6,470,105,925 | 169,797,628,574 | 0.509348344464 | 0.509347842345 | +173,766 |

(Rows 10^9 to 10^12 are reproduced exactly by the same run; see `logs/combine218_1e13.txt`.)

- Both weak proportions keep falling slowly towards 1/2 (0.51006 → 0.50935), with the tie share E/π(x) down
  from 0.02011 to 0.01870. G − L stays positive at 10^13; |G − L|/π(x) = 5.0·10^-7.
- **Largest tie with p_n ≤ 10^13: d_n = d_{n+1} = 300 at (6,537,587,646,371, 6,537,587,646,671,
  6,537,587,646,971)**, checked by Miller–Rabin and sympy (every integer in between composite). At 10^12 it was 228.
- Most frequent tied gap sizes up to 10^13: 6 (2,029,303,950), 12 (1,385,114,135), 18 (945,307,631),
  30 (745,371,964), 24 (602,746,565), 36 (225,440,772), 42 (225,028,147), 48 (95,683,687), 60 (76,154,152),
  54 (63,461,342). Ties of size 42 have almost caught up with size 36.
- E(10^13) = 6,470,105,925 equals the number of 3-term windows of consecutive primes in arithmetic progression
  below 10^13 in our separate #141 census (jh5dyp), computed with a different program.

## Method and checks

- `code/pg218.cpp` (primesieve 12.6) counts triples inside each chunk [k·10^9, (k+1)·10^9);
  `code/combine218.py` adds the two triples across each boundary (10,001 chunks; the 10^13 row needs the first
  chunk above 10^13). Same programs as the verified 10^12 table.
- π(10^13) = 346,065,536,839 = G + E + L, the known value.
- **Blind reviewer** (separate Claude instance, verdict CORRECT, programs in `check_reviewer/`): audited the
  boundary handling; checked all 10,001 chunk files for internal consistency (G+E+L = cnt − 2 internal triples,
  tie histogram sums to E, agreement with the #233/#238 chunk files) with zero failures; rebuilt the totals with its
  own combiner; recomputed 326 chunks (3.3 % of the range, including the windows around the 300 tie and across
  10^13, plus 240 random chunks) with **its own segmented sieve, no primesieve**: every regenerated file was
  byte-identical; confirmed the tie by Miller–Rabin.
- Not checked: the other 9,674 chunks were not recomputed by a second program.

Raw chunk files: `chunks_gap13.tgz` (33 MB), in `data/` as four parts; see `DATA.txt`.

Tools: Claude Opus wrote and ran the programs. No human check is claimed.

## Second session (independent recheck, 25 Dec 2026)

A third Claude session on another machine rebuilt the whole table from the 10,001 raw `t` chunk files with its
own combiner (tiling with no gap, G+E+L = cnt − 2 and tie histogram = E in every chunk, the two boundary triples
added by hand): every row from 10^9 to 10^13, π(x), the top-ten tie sizes and the largest tie reproduced exactly.
Its own Miller–Rabin confirms the 300 tie (all three are prime, with no other prime between them). It did not rerun any sieve.
