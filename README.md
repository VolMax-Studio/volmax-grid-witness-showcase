# Response Is Not Compliance — Real BESS Field Data

![Three real BESS datasets: what the measurements show, and what they cannot prove](figures/01-response-is-not-compliance.png)

> **Status: EXPLORATORY S0 — NOT INDEPENDENTLY REVIEWED.** These are exploratory measurement results. No verification status is claimed.

**A battery that visibly responds has not thereby been shown to comply.**

We analysed three public datasets from real battery energy storage systems:

- 50 kHz waveforms from the EPFL campus battery;
- 4-second operator data for the Australian battery BLYTHB1;
- 1-second plant data from the RWTH Aachen M5BAT battery.

All three show clear physical behaviour. None of them, on its own, can establish whether the battery met a contractual or grid-code requirement. For that, a contract, a time-stamped command record and a measurement-uncertainty budget are needed. Where those are missing, the answer is **ABSTAIN**. That is not a failure verdict.

This is a public summary of a private VolMax workbench study (20 November 2026). It is **not** a reproduction package: the analysis software remains private.

## 1. EPFL campus BESS: step responses at 50 kHz

Source: [DESL-EPFL point-on-wave data](https://github.com/DESL-EPFL/Point-on-wave-Data-of-EPFL-campus-Distribution-Network), commit `048fe92d`. The battery is 560 kWh / 720 kVA on a 20 kV campus network. Each capture lasts 2 seconds and was recorded at 50 kS/s on 12 channels.

| Capture | Protocol step | Observed change | Rise 10–90 % | Contract claim |
| --- | ---: | ---: | ---: | --- |
| Idle | 0 kW | +2.197 kW | n/a | ABSTAIN |
| 0 → −200 kW | −200 kW | −201.659 kW | 0.367 s | ABSTAIN |
| 0 → +200 kW | +200 kW | +197.435 kW | 0.449 s | ABSTAIN |
| 0 → −500 kW | −500 kW | −479.250 kW | 0.446 s | ABSTAIN |
| 0 → +500 kW | +500 kW | +490.625 kW | 0.841 s | ABSTAIN |
| −500 → +500 kW | +1,000 kW | +981.957 kW | 0.784 s | ABSTAIN |

**How the columns are defined.**

- Power is three-phase active power from the busbar voltages and the battery currents, using the gains EPFL documents, averaged over 20 ms.
- "Observed change" is the difference between the medians of two fixed windows, [0.10, 0.30) s and [1.75, 1.95) s. It is not an established steady state.
- Rise time is measured from a waveform-derived onset.

The results do not depend on the averaging method: across the five step captures, an independent block average agrees within 0.07–0.65 kW. The 0 → +200 kW capture is still drifting in its last 0.4 s, by 7.6 kW.

**Why ABSTAIN.** The data contain no time-stamped Modbus, PCS or BMS command. **A rise time is therefore not command-to-output latency.** Time is relative to the first sample, not to the command.

EPFL publishes this data without a reuse licence. We therefore report only our numerical results and do **not** reproduce plots of the EPFL waveforms.

## 2. AEMO BLYTHB1: measured power vs reference trajectory

![BLYTHB1: FPP reference trajectory vs 4-second SCADA, 19 Nov 2026](figures/02-aemo-blythb1-measured-vs-reference.png)

*Figure derived from AEMO material: public `NEXT_DAY_FPPMW` archive, file `PUBLIC_NEXT_DAY_FPPMW_20261120_0000000549559132.zip`. © AEMO; used under AEMO's copyright permissions.*

**Terms used.**

- **Reference trajectory:** AEMO's `SCHEDULED_MW` field in the Frequency Performance Payments (FPP) data, which is a reference trajectory used by AEMO.
- **Measured power:** the unit's 4-second SCADA power in the same file.
- **Data quality:** AEMO's own flag per row (1 = GOOD, 2 = SUSPECT, 0 = BAD, −1 = not used). All differences below use GOOD rows only.
- **Illustrative band:** ±1 MW, chosen by VolMax only to describe the data. It is not an AEMO, market or contractual tolerance.

| Item | Value |
| --- | --- |
| Period | 19 Nov 2026, 04:00–16:00 NEM time (UTC+10), 10,800 rows at 4 s, no gaps |
| Quality flags | 9,966 GOOD, 834 SUSPECT |
| Largest difference, good rows | **93.86 MW** at 13:48:52 (measured −39.22 MW, reference +54.64 MW) |
| Mean absolute difference, good rows | 3.09 MW |
| Contiguous episodes outside the illustrative ±1 MW band | 317, all **descriptive** |

**Why ABSTAIN.**

- AEMO's `SCHEDULED_MW` is a Frequency Performance Payments reference trajectory, **not an EMS command**.
- The measurement is unit-level SCADA, **not an independent PCC record**.
- The ±1 MW band is illustrative, **not a contractual tolerance**.
- The 93.86 MW difference and the 317 episodes are descriptive statistics of the public data. They are **not** confirmed faults, incidents or breaches of any obligation by the BLYTHB1 unit or its operator.

## 3. RWTH Aachen M5BAT: plant connection point vs inverters

![M5BAT test 2: schedule, PCC and inverter sum; block residuals and SoC](figures/03-m5bat-test2-two-view.png)

*Figure derived from the RWTH Aachen M5BAT dataset (ISEA, RWTH Aachen University, doi:[10.18154/RWTH-2025-06555](https://doi.org/10.18154/RWTH-2025-06555), CC BY 4.0). Changes: resampled into 15-minute block statistics and plotted by VolMax.*

The analysis compares two views of the same plant, against the 15-minute schedule:

- **View 1:** the 10 kV point of common coupling (PCC);
- **View 2:** the four LMO inverters (AC, DC and state of charge).

Each test covers 259,201 one-second rows and 288 schedule blocks.

**Test 2 (consistent timestamps, no SoC dropouts)**

- **Time alignment.** Measurement and schedule align at zero shift: r = 0.99985, RMSE 23.2 kW. A +60 min header-timezone shift is ruled out (r ≈ 0.34).
- **Full blocks.** 7 of 288 blocks exceed an illustrative ±50 kW screen (p95 34.1 kW).
- **After the first 30 s.** When the first 30 s of each block (the polarity-reversal ramp) are excluded, 5 of those 7 blocks fall to 0.5–2.4 kW (p95 2.2 kW). They are classified as **ramp-dependent**, not as proven false alarms, because without a contract it is unknown whether that window is permitted.
- **High state of charge.** The 2 blocks that still exceed occur at high state of charge (90.6 % and 92.9 %), consistent with charging taper.
- **Telemetry lag.** The inverter sum trails the PCC by about 1 s: the mean absolute error drops from 16.4 to 15.9 kW when the lag is applied.

**Test 1**

- **Data issues.** The schedule calendar does not match the measurement period, and there are 9,745 rows in which the battery management system reports zero state of charge.
- **Exceedances.** 9 of 288 blocks exceed the screen, both over full blocks (up to 674 kW) and after the first 30 s (up to 677 kW). All of them end at 2.8–5.4 % state of charge. They remain unclassified.

**Why ABSTAIN.** The data come with no accepted FAT/SAT contract and no total measurement uncertainty. It is also ambiguous whether the ramp window is permitted, and the timezone metadata conflicts.

## What these results do not establish

- Command-to-output latency, PCS acknowledgement or BMS derating timing.
- Compliance or non-compliance with any contract, grid code or market requirement.
- Accredited measurement traceability or a complete uncertainty budget.
- Any fault, defect or performance failure at the named installations.
- Any verification status: these are exploratory S0 results, not independently reviewed.

## Contents

| Path | Content |
| --- | --- |
| `README.md` | This summary |
| `figures/01-response-is-not-compliance.png`, `.svg` | Headline figure (VolMax) |
| `figures/02-aemo-blythb1-measured-vs-reference.png` | Derived from AEMO data |
| `figures/03-m5bat-test2-two-view.png` | Derived from the M5BAT dataset (CC BY 4.0) |
| `data/verification-summary.json` | Numerical results for all three datasets, copied from the private reports |
| `PROVENANCE.md` | Where the numbers and figures come from |
| `RIGHTS.md` | Rights and attribution for each artifact |
| `SHA256SUMS` | Package manifest |

## Sources and attribution

- **EPFL:** DESL-EPFL, *Point-on-wave Data of EPFL campus Distribution Network*, GitHub, commit `048fe92d4a58fd728d7b41c8a084f52a7b09b96e`. No reuse licence declared, so no data or figures are reproduced here.
- **AEMO:** Australian Energy Market Operator, public FPP data (`NEXT_DAY_FPPMW`), 20 Nov 2026 file. © AEMO; used with attribution under [AEMO copyright permissions](https://aemo.com.au/privacy-and-legal-notices/copyright-permissions).
- **M5BAT:** ISEA, RWTH Aachen University (2025), *Improving Real-World Execution of Optimized Trading Schedules for Large-Scale Battery Storage Systems through Data-Driven Component Parametrization: Dataset*, doi:10.18154/RWTH-2025-06555, CC BY 4.0.

No raw third-party data is included. No dataset provider endorses this analysis.

---

VolMax Studio Lab d.o.o. · Independent Technical Verification · [www.volmax-studio.rs](https://www.volmax-studio.rs) · volmax.core@gmail.com
Copyright © 2026 VolMax Studio Lab d.o.o. All rights reserved, except third-party material as stated in [RIGHTS.md](RIGHTS.md).
