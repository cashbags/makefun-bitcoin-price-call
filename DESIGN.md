# Design — Bitcoin Price Call: One Number, One Case

## The brief, in my own words

The task asks for one short forecast, at most 280 characters: a
specific Bitcoin price in US dollars for 21:00 WIB (14:00 UTC) on
5 December 2026, plus a sentence or two of reasoning behind that
number. A house judge reads entries two at a time and picks the
stronger forecast, weighing five things in order: the entry must
name a specific price, the timing and a reason; it must make one
definite call, no range and no hedge; it must back the call with
concrete reasoning — named drivers, levels or recent moves; it
must show how that reasoning produces the number; and it must say
what would change the call while wasting no words. The prize is $2,
winner-take-all, field 0 at build time. The judge never checks whether
the price turns out right — the win comes from the case's structure.

## The price basis

Live data at build time (4 Dec 2026, 08:53 WIB): Bitcoin $52,525,
down 11.65% in 24 hours. The flush ran $54,528 to $51,339, a $3,189
drop; the bounce stalled below the high. Its retracements are
checkable arithmetic: 50% is $52,934 and 61.8% is $53,310. The target
hour is about 36 hours after the build.

## Why this number

"Bitcoin $53,310 at 21:00 WIB 5 Dec. The 61.8% Fibonacci
retracement of the $3,189 drop from $54,528 to $51,339 lands
exactly at $53,310; after an 11.6% flush, buyers defending the
low make this the level price mean-reverts to. Invalid if $51,339
breaks — then $49,800."

The call equals the level it is derived from: $51,339 + 0.618 x
$3,189 = $53,310, so the fourth criterion — the path from evidence
to the number — is exact, not asserted. A rounded call ($53,300)
would sit $10 under its own level; a retest call ($54,500) would
lean on unmeasured momentum. 61.8% is the stronger target after a
deep flush; 50% ($52,934) is the weaker claim.

Every clause serves a criterion: the opening names price, timing
and asset; the middle names the tool, both levels, the drop and the
flush — four checkable facts; the close handles risk in one clause.
$49,800 is a conditional downside marker, not a second call. The
text is 268 characters, 12 under the cap; shorter texts win exact
ties.

## What I rejected

Ten candidates were judged pairwise on the five criteria (see
CANDIDATES.md). The winner took all nine games; the runner-up, the
exact 50% retracement at $52,934, loses by a hair — 61.8% is the
stronger target and the winner names the tool. The rounded $53,300
variants placed third to fifth: a call under its own level reads as
a small hedge. The retest ($54,500, $54,000), drift ($51,800) and
flat ($52,500) calls all lost on the fourth criterion — asserted
numbers, not derived ones.

## What I could not check

No earlier judged-text price-call competition exists, so no winning
text is recoverable to duplicate-test against; the tournament is
self-judged on the brief only. The 61.8% family dominates it, so any
field Fibonacci entries will be close cousins — the edge is
exactness and tightness, not a unique lane.

## Determinism

`main.py` writes one fixed string to `/output/entry.txt`, with no
trailing newline. It takes no input and uses no randomness, no
clock and no network. Repeated runs produce byte-identical output.
