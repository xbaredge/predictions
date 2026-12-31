# Changelog

Model and format changes, newest first. Published rows are never rewritten, so this file is how
a change in meaning is announced.

## 2026-12-31 — model generation 3 for league matches

- League matches are published with a new model generation from the run of 31 December 2026.
- From the week of 4 January 2027, `board.csv` and `picks.csv` name the generation of every row in
  a new column, `model_generation`. In `picks.csv` and `settled.csv`, `price` and `price_basis` are
  called `odds` and `odds_basis` from then on. Files already published keep their form.
- When you assess the probabilities, take each generation by itself.
- Clarified in `METHODOLOGY.md`: picks are selected by the system's own rules, not by the published
  probability. This has not changed.

## 2026-12-28 — model generation 2 for league matches

- League matches with run dates 28 to 30 December 2026 were published with a new model generation.
  Their `model` column reads as before. (Entry added on 31 December 2026.)

## 2026-11-25 — the ledger opens

- The record starts on 20 November 2026, with the website's track record. The predictions from
  20 November until today were first committed in the pre-launch ledger,
  [`predictions-prelaunch-v1-2026`](https://github.com/xbaredge/predictions-prelaunch-v1-2026),
  and are carried over as `METHODOLOGY.md` describes: commitments and timestamp proofs byte for
  byte, picks re-issued at the website's odds in `picks_reissued.csv`.
- The odds are the ones the website showed: the average of at least three bookmakers (`mean`),
  a pick's minimum odds (`min`), or the model's own estimate where no bookmaker quoted the market
  (`estimate`). Reference odds are averages of at least three bookmakers. No odds are one
  bookmaker's or exchange's quote, and no fair odds are derived from a single bookmaker.
- Early picks are included from the start, with their own commitments (`commitments/early/`) and
  files (`early.csv`, `early_settled.csv`).
- Probabilities are served by `v3/binary`: one gradient-boosted model per market, plus a serving
  layer. The `model` column reads `v3/binary/published`: the
  probability is the one the website shows.
