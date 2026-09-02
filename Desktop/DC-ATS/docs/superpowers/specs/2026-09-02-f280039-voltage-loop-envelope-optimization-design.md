# F280039 Voltage-Loop and Peak-Envelope Optimization Design

Date: 2026-09-02

## Objective

Retune the outer voltage loop of the approved three-phase F280039 peak-current controller so that the current-peak envelope settles quickly after the 90 ms loaded soft start and remains quiet in long steady operation. The optimization must preserve the selected 1.2 A/us CMPSS slope, 55 A peak ceiling, 80 kHz switching frequency, three-phase 120-degree interleaving, 90% QH duty ceiling, 15 kW load, and 3000 uF external capacitance.

The authoritative plant is the MATLAB R2022a Specialized Power Systems switching-device model with QH and QL RDS(on) set to 1.1 times their room-temperature nominal values. No Python plant result may be used for selection.

## Variables

Scan the voltage-loop execution divider and PI parameters together.

Voltage-loop divider candidates:

```text
4, 8, 16
```

These correspond to 20 kHz, 10 kHz, and 5 kHz at the fixed 80 kHz switching rate. Divider 1 and divider 2 are excluded.

Coarse PI candidates:

```text
Kp = 0.15, 0.20, 0.25, 0.30, 0.35 A/V
Ki = 100, 175, 250, 325, 400 A/(V*s)
```

The existing `Kp=0.30`, `Ki=400` setting is naturally included in this grid. The controller continues to implement the integral increment as `Ki * error * voltage_loop_Ts`; therefore changing the divider changes the discrete update period without silently changing the continuous-time Ki definition.

The coarse matrix contains 75 candidates:

```text
3 dividers * 5 Kp * 5 Ki
```

After coarse screening, take the best five eligible coarse candidates and generate a local grid around each one:

```text
Kp_local = Kp_coarse + {-0.025, 0, +0.025} A/V
Ki_local = Ki_coarse + {-50, 0, +50} A/(V*s)
```

Remove combinations already present in the coarse grid and remove duplicates produced by overlapping neighborhoods. This creates no more than 45 additional simulations. Divider is not changed inside a local neighborhood. Rank local candidates by the same gates and lexicographic metrics as the coarse candidates. The best three distinct divider/Kp/Ki combinations across the combined coarse and local results advance to Stage 2.

## Fixed controls

The following remain unchanged throughout the scan:

- Fixed switching frequency: 80 kHz.
- Three phases interleaved by 120 degrees.
- Fixed descending CMPSS-equivalent slope: 1.2 A/us.
- Peak-current command and ramp ceiling: 55 A.
- Ramp start offset: 0.5 A.
- No independent 48 A CBC branch; COMPL remains unused.
- QH planned-duty maximum: 90%.
- Two-stage planned QH/QL duty law.
- Ninety-millisecond cubic soft-start target generated in the 1 ms task.
- High-side output-current feedforward updated every 80 kHz cycle.
- Voltage PI output is a phase peak-current component, not an average-current command.
- Existing ADC, device-loss, inductance, capacitance, load, and blanking parameters.

## Peak-envelope definition

For each 80 kHz switching period, extract the maximum current of each phase:

```text
IpkA[k], IpkB[k], IpkC[k]
```

Define the common peak sequence as:

```text
Ipk_common[k] = mean(IpkA[k], IpkB[k], IpkC[k])
```

Apply a 16-cycle moving average to `Ipk_common`. This 200 us smoothing removes the one-plant-step peak quantization caused by the 100 ns screening solver without hiding the low-frequency voltage-loop envelope. Apply the same 200 us moving average to Vout for the envelope test.

The long steady window is 200--240 ms. Hard envelope limits are:

- Smoothed common peak-current peak-to-peak value no greater than 0.5 A.
- Smoothed Vout peak-to-peak value no greater than 0.5 V.
- Envelope settling time no greater than 150 ms.

Envelope settling time is the earliest time at or after the 90 ms soft-start endpoint for which every following 20 ms rolling window through 240 ms satisfies both peak-to-peak limits. A first-in-band sample is not sufficient.

Also record, without substituting them for the common-envelope limits:

- Raw per-phase cycle-peak peak-to-peak values.
- Smoothed per-phase peak-to-peak values.
- Three-phase peak spread RMS.
- Dominant common-envelope frequency from 20 Hz to 3 kHz.
- Ipk reference, voltage-PI contribution, and output-current-feedforward peak-to-peak values.
- Vout and Boost_Vout_Sen peak-to-peak values.

## Stage 1: 260 V long steady screening

Run the 75 coarse candidates and no more than 45 locally refined candidates at the worst startup input of 260 V:

```text
0 ms: cold loaded start with 15 kW and 3000 uF
90 ms: cubic soft-start target completes
200--240 ms: formal steady-envelope window
250 ms: simulation ends; no load step
```

Use the existing 100 ns SPS plant step for this screening stage. A candidate is eligible for Stage 2 only if it satisfies:

- Vout enters 526.5--553.5 V within 100 ms.
- The existing 20 ms in-band startup hold completes by 120 ms.
- No phase current exceeds 55 A.
- No missing QH frame or model fault occurs.
- The three approved envelope limits pass.

Rank eligible candidates lexicographically by:

1. Earliest sustained envelope settling time.
2. Lowest steady common-current envelope peak-to-peak value.
3. Lowest steady Vout envelope peak-to-peak value.
4. Lowest maximum phase current.

Use the coarse ranking to seed the five local neighborhoods. After local refinement, advance the best three distinct divider/Kp/Ki combinations from the combined result set.

## Stage 2: three-input full-flow verification

Run each of the three finalists at 260 V, 335 V, and 410 V:

```text
0--250 ms: cold loaded soft start and long steady operation
250 ms: 15 kW to zero-load cut
280 ms: zero load to 15 kW reload
330 ms: simulation end
```

This stage contains nine simulations at the 100 ns plant step. In addition to the Stage 1 hard gates, every case must satisfy:

- Actual resistor current falls below 5% of its pre-unload value, or 0.5 A, while the breaker command is open.
- Vout remains within the approved dynamic bounds or returns with sustained settling no later than 5 ms.
- Boost_Vout_Sen remains below the 590 V comparator threshold.
- Reload also satisfies the sustained 5 ms recovery rule.
- The 200--240 ms steady-envelope limits pass at every input.

Select the final PI/divider combination by worst-case results across all nine cases, using the same lexicographic order as Stage 1 and then the smallest dynamic voltage excursion.

## Final 25 ns confirmation

Rerun the selected final combination at 260 V, 335 V, and 410 V with the SPS plant step reduced from 100 ns to 25 ns. Use the same 330 ms full-flow chronology and hard gates. This confirmation separates real control-envelope movement from the one-step comparator timing quantization visible in the 100 ns model.

The final report must show both:

- Smoothed control-envelope metrics, used for PI selection.
- Raw per-cycle peak-point movement at 100 ns and 25 ns, used to disclose numerical timing resolution.

### Numerical-resolution acceptance clarification

The completed 75-case 100 ns grid showed that every stable candidate retained a coherent raw common-peak platform close to `Vin/L * 100 ns`: 0.710 A at 260 V, 0.920 A at 335 V, and 1.131 A at 410 V. This prevents a strict raw `0.5 A` decision at the screening step even after the specified 16-cycle average. Genuine high-gain limit cycles remained distinguishable at 2.2--2.5 A.

Therefore the 100 ns coarse, local, and Stage 2 runs retain the raw metric and use `max(0, measured_pp - Vin/L*TsPlant)` only for screening and ranking. The final 25 ns cases do not receive this allowance: each input must meet the original raw common-envelope limit of 0.5 A, the raw Vout-envelope limit of 0.5 V, and the 150 ms sustained-settling limit. This clarification is based on solver-resolution evidence and does not change the controller.

## Deliverables

- Reproducible R2022a voltage-loop scan entry point.
- CSV and MAT files for all Stage 1 coarse and locally refined candidates.
- CSV and MAT files for all Stage 2 finalist cases.
- Three final 25 ns full-flow MAT cases.
- A continuous full-time waveform for each final input case covering startup, long steady operation, unload, and reload.
- A peak-envelope detail figure covering 90--250 ms.
- Updated HTML test report with PI/divider comparison, envelope pass/fail, dynamic performance, and the final recommendation.
- Updated F280039 firmware reference parameters only after the winning combination passes final confirmation.

## Scope exclusions

- No change to the 1.2 A/us slope or 55 A ceiling.
- No change to output-current feedforward during this optimization.
- No additional voltage filter, notch filter, current loop, CBC path, or dynamic slope scheduling.
- No divider 1 or divider 2 case.
- No average-current-mode conversion.
- No Python simulation used for acceptance.
