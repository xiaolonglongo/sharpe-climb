# Small combined tuning: wider deadband, stronger pair tilt, more momentum

Five one-line constant changes, each screened positive on the public samples
before combining. No new files, no new logic, no new imports.

## Changes

- `strategy/execution.js` — `BAND` 1.4 -> 2.5: widen the execution deadband
  (fewer small trades against the reference book).
- `strategy/execution.js` — `STEP_DAY` 0.88 -> 1.0: track the reference book
  fully instead of 88% per day.
- `strategy/challenger.js` — `SP_TILT` 5.0 -> 8.0: stronger JITOSOL-SOL
  spread tilt in the challenger alpha.
- `strategy/index.js` — `PRIM_MOM` 0.06 -> 0.12: more weekly-momentum weight
  in the primary drift QP.
- `strategy/index.js` — `MOM_DAMP` 0.55 -> 0.7: less damping of the momentum
  book.

## Local screening (32 public samples, candidate vs head)

| set | cand Sharpe | head Sharpe | delta | rho | gross | 2x-cost delta |
|-----|-------------|-------------|-------|-----|-------|---------------|
| orig32 | 6.77 | 6.70 | +0.074 | 0.9990 | 0.547 | +0.071 pass |
| mirror32 | 6.85 | 6.81 | +0.043 | 0.9987 | 0.552 | +0.038 pass |
| half1 (16) | 7.60 | 7.59 | +0.011 | 0.9991 | 0.608 | +0.003 pass |
| half2 (16) | 5.86 | 5.72 | +0.149 | 0.9989 | 0.485 | +0.151 pass |

Each knob was also screened alone (sweep logs in the work directory):
BAND 2.5 +0.070/+0.029, SP_TILT 8.0 +0.039/+0.014, PRIM_MOM 0.12
+0.042/+0.018, STEP_DAY 1.0 +0.018/+0.004, MOM_DAMP 0.7 +0.012/-0.001
(orig/mirror deltas). The combination is roughly additive and positive on
every split. Mean gross stays 0.547, safely above the 0.5 floor; turnover
unchanged at 0.0030/h.

## Honest expectation

The check needs roughly +0.5 true Sharpe gain (margin ~0.335 at head Sharpe
~6.7, check SE ~0.037 at rho ~0.999). This change's screened gain is
~+0.05-0.07, well short of that, so it will most likely be refused on the
paired test. It is submitted as the best found after 20 screened tweaks: the
head is already very well tuned and no single-knob or structural variant
tested came close to the bar.
