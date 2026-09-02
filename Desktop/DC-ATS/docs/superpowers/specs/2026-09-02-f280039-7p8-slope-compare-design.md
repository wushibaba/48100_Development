# F280039 55 A / 7.8 A-us Slope Compensation Comparison Design

Date: 2026-09-02

## Objective

Use the existing MATLAB R2022a Simulink Specialized Power Systems device-level model to compare the approved baseline against a high-slope candidate. The comparison determines whether a 7.8 A/us CMPSS-equivalent descending ramp remains usable when the permitted phase peak current is raised to 55 A.

## Compared configurations

Only two configurations are included.

### Baseline

- Peak-current command ceiling: 46 A.
- Model absolute peak clamp and pass/fail limit: 48 A.
- Fixed slope compensation: 0.35 A/us.
- Ramp start offset: 0.5 A.

### Candidate

- Peak-current command ceiling: 55 A.
- Model absolute peak clamp and pass/fail limit: 55 A.
- Fixed slope compensation: 7.8 A/us.
- Ramp start offset: 0.5 A.
- CBC is excluded from this comparison; 55 A is the model/control peak ceiling, not a simulated independent CBC trip.

## Controlled variables

All other settings remain identical between the two configurations: 80 kHz fixed switching frequency, three phases interleaved by 120 degrees, QH maximum duty of 90%, two-stage soft start, voltage-loop gains/divider, output-current feedforward, blanking time, plant parameters, MOSFET model including the previously approved 1.1 times room-temperature RDS(on), load, and solver settings.

The existing descending-threshold convention remains unchanged:

```text
Icmp(t) = min(Ipeak_limit, Ipeak_ref + 0.5 A)
          - slope * max(t - blanking_time, 0)
```

No new dynamic ramp scheduling or start-offset compensation is introduced.

## Simulation matrix

Run both configurations at 260 V, 335 V, and 410 V input for:

- Loaded startup into the existing 3000 uF external capacitive load and rated-load setup.
- Existing dynamic load-step scenario used by the F280039 SPS validation.

The R2022a SPS circuit model is authoritative. Fast mathematical-model results may be used only for diagnostics and must not replace SPS results.

## Measurements

Export configuration-tagged data and waveforms for:

- Output and internal boost voltage versus time.
- QH and QL planned/actual duty or gate waveform versus time.
- All three phase-inductor currents versus time.
- Actual maximum phase current and minimum valley current.
- Comparator threshold trajectory and requested peak-current reference.
- Startup completion time and voltage overshoot.
- Dynamic recovery time against the existing 5 ms target.
- Consecutive-cycle peak alternation, to expose half-switching-frequency behavior.
- Fault/missing-frame indicators already present in the model.

## Pass/fail interpretation

The candidate must not exceed 55 A and must retain successful startup at all three input voltages. Dynamic recovery remains subject to the existing 5 ms requirement. The comparison report must also state whether the 7.8 A/us ramp collapses the comparator threshold before the intended current peak or materially changes the meaning of the voltage-loop peak-current command.

A failed candidate is still a valid result; the simulation must not retune unrelated PI, feedforward, duty, offset, or soft-start parameters to make it pass.

## Deliverables

- A reproducible two-configuration R2022a SPS comparison runner.
- CSV/MAT result summaries and waveform exports under a configuration-specific results directory.
- An HTML comparison section/report that links the configuration, cases, metrics, and waveforms.
- Updated F280039 firmware reference parameters only if the user later approves adopting the candidate; this comparison alone does not silently replace the baseline firmware design.

## Scope exclusions

- No intermediate 55 A / 0.35 A-us case.
- No CBC behavior.
- No re-tuning of voltage/current control gains.
- No dynamic slope scheduling.
- No RC-delay compensation.
- No Python plant simulation.
