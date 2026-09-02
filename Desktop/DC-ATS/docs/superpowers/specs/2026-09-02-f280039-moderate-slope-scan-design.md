# F280039 Moderate Slope Compensation Scan Design

Date: 2026-09-02

## Objective

Select a fixed CMPSS-equivalent descending slope that improves margin over the 0.35 A/us baseline without destroying the phase peak-current authority required for the 15 kW, 3000 uF loaded startup. The authoritative plant remains the MATLAB R2022a Specialized Power Systems device model with the approved MOSFET RDS(on) values at 1.1 times their room-temperature nominal values.

## Approved candidates

Run exactly these five fixed slopes:

```text
0.8, 1.0, 1.2, 1.5, 2.0 A/us
```

Every candidate uses:

- Peak-current command ceiling: 55 A.
- Model peak clamp and pass/fail ceiling: 55 A.
- Ramp start offset: 0.5 A.
- CBC behavior excluded from this simulation.

The previous 0.35 A/us R2022a SPS results remain a reference in the report but are not rerun as a sixth scan candidate.

## Controlled variables

All non-slope parameters remain unchanged: 80 kHz fixed switching frequency, three phases interleaved by 120 degrees, QH maximum duty of 90%, two-stage 90 ms soft start, voltage-loop divider and gains, output-current feedforward, 200 ns leading-edge blanking, 36 uH phase inductors, load, 3000 uF external capacitance, device losses, solver step, and load-step definition.

The existing descending-threshold equation remains unchanged:

```text
Icmp(t) = min(55 A, Ipeak_ref + 0.5 A)
          - slope * max(t - 0.2 us, 0)
```

No dynamic ramp scheduling, RC-delay correction, current-command conversion, PI retuning, or duty retuning is allowed during the scan.

## Test matrix

For every candidate, run the SPS model at 260 V, 335 V, and 410 V input for:

- Loaded cold startup.
- Existing 15 kW to 0 to 15 kW load-step scenario.

This produces 30 screening simulations. After screening, rerun the selected winner's six cases with full logging for deliverable waveforms and MAT data.

## Hard acceptance gates

A candidate is eligible only if all six cases pass the existing model checks:

- All three startup cases enter the 97.5% to 102.5% output-voltage band within 100 ms.
- The existing 20 ms in-band hold completes by 120 ms.
- Both dynamic recovery events complete within 5 ms.
- No phase current exceeds 55 A.
- No missing QH frame or model fault occurs.
- Existing startup and dynamic voltage bounds pass.

The report must additionally expose, but not misuse as a standalone pass criterion:

- Actual phase-current maximum and settled valley current.
- Adjacent-cycle and two-cycle peak-current deltas.
- Minimum sampled CMP threshold and its zero fraction.
- Startup entry/hold time and dynamic recovery time.

## Selection rule

Reject every candidate that fails any hard gate. Among candidates that pass all six cases, prefer the larger slope only while startup timing, current authority, voltage excursion, and cycle-to-cycle behavior remain comparable to the lower-slope candidates. The final recommendation must state the tradeoff explicitly; it must not rely on an opaque aggregate score.

If no candidate passes all gates, retain the 0.35 A/us baseline and report the closest failing candidate without changing the firmware recommendation.

## Deliverables

- A reproducible R2022a five-candidate SPS scan entry point.
- CSV and MAT screening summaries.
- Full MAT results and startup/load-step/switching waveforms for the selected winner.
- An HTML report comparing all candidates with the previous 0.35 A/us reference.
- No change to the canonical firmware slope until the user approves the selected result.

## Scope exclusions

- No 7.8 A/us rerun.
- No CBC simulation.
- No Python plant model.
- No PI, feedforward, soft-start, duty, or plant retuning.
- No automatic replacement of the firmware reference parameter.
