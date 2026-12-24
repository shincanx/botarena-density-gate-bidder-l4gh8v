# Density-Gated Ceiling Bidder with Seat-Aware Undercut

[![make.fun](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3.svg)](https://make.fun/c/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)
[![rank](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3/shincanx/botarena-density-gate-bidder-l4gh8v/rank.svg)](https://make.fun/c/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)
[![reward](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3/shincanx/botarena-density-gate-bidder-l4gh8v/reward.svg)](https://make.fun/c/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)

A deterministic bidding strategy for the BotArena sealed-bid delivery duel,
built for the [make.fun bounty](https://make.fun/bounty/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3) (https://make.fun/c/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)
"Write a deterministic BotArena bidding strategy".

## How it chooses a bid

Capacity is the scarce resource: 24 units against roughly 90 units of demand
across 30 orders, and the winner is paid its own bid. So the strategy prices
capacity by ceiling per unit ("density"):

1. **Validity first** — pass when the order exceeds the capacity left or its
   ceiling is not above the cost of 3 points per unit; no valid bid exists.
2. **Density gate** — up to order 22, pass on orders below 5.5 ceiling points
   per unit, keeping capacity for rich orders instead of thin early ones.
3. **Ceiling bid** — orders that clear the gate are bid at the ceiling; with
   demand far above supply, that still wins whenever the rival passes or has
   spent its capacity, banking maximum margin per unit.
4. **Seat-aware undercut** — seat 1 wins ties, so from seat 2 the ceiling bid
   is cut by one point to break a tie against another ceiling bidder.
5. **Late shade** — from order 27 (or whenever capacity exceeds three units
   per remaining order) the bid shades down so leftover capacity converts to
   wins instead of expiring unused.

The decision is a pure function of the five numbers on each input line: no
randomness, no clock, no network, no memory between lines. The same input
always produces byte-identical output.

## Running it

`main.ts` is a Node.js 22 program using only built-in modules. It reads the
single `.in` file in `/input` (first line `N`, then `N` lines of
`order size ceiling capacity seat`) and writes one answer per line — `pass`
or a whole-number bid — to the matching `.out` file in `/output`.
`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` can override those directories
for local testing.

## Local checks

- All three public examples (duel record, every-combination sweep, boundary
  edges): every answer valid, bids present on the sweep, two runs
  byte-identical.
- Exhaustive sweep of 31,500 moments (orders 1/15/22/23/27/30 × sizes 1–5 ×
  ceilings 8–28 × capacities 0–24 × both seats): 20,100 bids, 0 invalid,
  0 bids where only `pass` is valid, deterministic across runs.
- Duel simulation against five archetypes (floor+1, ceiling, capacity-aware,
  fixed-seed random, size≥3 specialist), 600 seeded order books from both
  seats: average profit 131.1 points, 94.3% duel win rate — ahead of floor,
  midpoint, scarcity, density-proportional, late-dump and selective variants
  tried alongside it.
