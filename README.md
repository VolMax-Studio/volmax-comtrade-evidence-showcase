# When Is a Harmonic Measurement Meaningful?

**VolMax Studio Lab · COMTRADE evidence showcase · December 2026**

> **Status: EXPLORATORY S0 — NOT INDEPENDENTLY REVIEWED.**
> These are results from a private VolMax workbench study. No external party has reviewed or ratified them. They are not an IEC 61000-4-30 power-quality measurement or a certified test report.

![Headline: RMS/Parseval checks pass on all 30 channels; steady-state THD-F is reported on 12](figures/01-headline.png)

## The question

A computer can always produce a THD number from a waveform. The arithmetic can be exactly right and the number can still say nothing useful. This study separates two questions:

1. **Is the computation numerically correct?** On every channel, RMS values computed in the time domain and by Parseval's identity in the frequency domain agree.
2. **Is the result's interpretation justified?** A whole-record *steady-state* THD-F number is reported only when the channel is stationary under a stated criterion. Otherwise the study **abstains**.

## The records: synthetic and real, kept apart

| Class | Records | Origin | Licence |
|---|---|---|---|
| **Synthetic reference** | PQM-11_VSD-HARMONICS, FDR-2214_AG-FAULT, PQM-07_SAG-68PCT, PQM-22_MCC-SAG-865 | Generated from a model, not recorded on a real network. Station and device names in the headers are illustrative. | CC0 1.0 |
| **Real, anonymized** | OscGrid record `401eab5ab369f230eee264121df0d6eb` | Published in the OscGrid v6 dataset of real-world oscillograms from electric power grids. VolMax did not independently verify its origin. | CC BY 4.0 |

Results from the two classes are never pooled. **FDR-2214_AG-FAULT is a modelled fault scenario. It is not a recorded substation fault.**

## Criterion used in this study

- **Steady-state THD-F:** harmonic orders 2–15 relative to the fundamental, computed over the whole record.
- **ABSTAIN (non-stationary)** applies when either of these is true:
  - the per-cycle RMS spread exceeds **8.0 %** of the median cycle RMS (for the real record, the total spread or the AC-only spread); or
  - a sag or swell is detected on the channel.
- An abstention withholds the *steady-state interpretation*. It does **not** claim that THD is undefined during transients. Time-resolved harmonic analysis of a transient is a different measurement and was outside the scope of this study.

## Results: synthetic reference records (CC0)

| Record | Sampling, length | RMS / Parseval | Events | Steady-state THD-F |
|---|---|---|---|---|
| PQM-11_VSD-HARMONICS | 6.4 kHz, 1.2 s (7,680 samples) | pass, 6/6 | none | **reported, 6/6:** VA 6.43 %, VB 6.44 %, VC 6.39 %; IA, IB and IC 23.39 % each (cycle RMS spread 5.30–5.51 %) |
| FDR-2214_AG-FAULT | 4.8 kHz, 0.5 s (2,400 samples) | pass, 6/6 | Sags on VA, VB, IA, IB and IC; swells on IA. PROT PICKUP at 160.0 ms, 52A TRIP at 195.0 ms (from first sample) | **VC reported: 1.65 %** (spread 6.01 %, no sag or swell). ABSTAIN on VA, VB, IA, IB and IC |
| PQM-07_SAG-68PCT | 3.2 kHz, 0.85 s (2,720 samples) | pass, 6/6 | Three-phase voltage sag, about 13.0 → 8.47 kV RMS (VA) | ABSTAIN, 6/6 (voltage spread 32.1 %, current spread 14.1 %) |
| PQM-22_MCC-SAG-865 | 3.2 kHz, 0.9 s (2,880 samples) | pass, 6/6 | Three-phase voltage sag, about 0.235 → 0.198 kV RMS (VA) | ABSTAIN, 6/6 (voltage spread 13.7–13.8 %) |

In the fault record the current spreads are very large: before the fault the current is close to zero, so the median cycle RMS is small. These values are listed in `data/verification-summary.json`, but they mean only "far beyond the 8.0 % criterion" and should not be read as a magnitude.

![Synthetic records: one abstaining channel, three reported channels](figures/02-synthetic-cc0-waveforms.png)

## Results: one real anonymized record (OscGrid v6)

- **Record:** FLOAT32, 4.0 kHz, 50 Hz nominal, 2,000 samples (0.5 s), six analog channels.
- **RMS / Parseval:** pass on all six channels (largest relative difference 1.9 × 10⁻¹⁶).
- **Steady-state THD-F:** reported on five stationary channels.

  | Channel | THD-F | Total cycle RMS spread | AC-only cycle RMS spread |
  |---|---|---|---|
  | I phase A | 1.51 % | 0.85 % | 0.85 % |
  | I phase C | 4.18 % | 2.53 % | 3.69 % |
  | U phase A | 0.24 % | 1.33 % | 1.34 % |
  | U phase B | 0.23 % | 2.01 % | 1.99 % |
  | U phase C | 0.18 % | 1.40 % | 1.35 % |

  I phase C also contains a decaying DC component. Its excursion is about 15 % of the median AC cycle RMS. It does not change the stationarity outcome.
- **ABSTAIN:** I phase B. Its total spread is 9.47 % and its AC-only spread is 18.41 %. The waveform has a transient in the first cycle.

![Real record: one stationary and one transient current channel](figures/03-oscgrid-real-record.png)

**Selection disclosure.** The archive `4000hz_sampling.7z` contains two records. This one was chosen because one file contains both stationary channels and an abstaining channel. That makes it an illustration, not a representative sample of OscGrid.

## A normalized signal is not a calibrated measurement

The OscGrid samples are min-max normalized FLOAT32 values in **[0, 4096]**. The channel scaling (a·x + b) gives numbers in the declared kA or kV units, but the record cannot establish physical calibration, CT/VT accuracy or the instrument's headroom. The headers are anonymized: blank station and device, a placeholder date of 01/01/0001, and primary/secondary ratio 1:1.

Waveform extremes reach 0 and 4096 because the data were rescaled to that range. The longest run of consecutive samples at a boundary is 2 or less, which is consistent with rescaling at the sampling crests. **This is not evidence of ADC saturation, and it is not evidence that there was no saturation either.** The reported THD-F and relative RMS spread metrics are invariant under uniform nonzero multiplicative scaling. Additive offsets can affect total RMS and its relative spread. The reported values refer to the processed waveform and do not establish physical calibration. Any absolute kA or kV value from this record is unverified.

## Limitations

- **Scope:** five records with 30 channels in total; 24 are synthetic and 6 are real. This is not a population statistic.
- **Review:** exploratory S0 workbench results with no independent review or ratification.
- **What a passing check shows:** RMS/Parseval agreement shows that the arithmetic is internally consistent. It does not show that the sensors, CT/VT ratios or anti-aliasing filters were accurate.
- **THD-F definition:** harmonics up to order 15 only. It excludes interharmonics, DC and high-frequency noise.
- **The 8.0 % threshold:** a study design choice, not a value taken from a standard. A different threshold could move borderline channels. For example, FDR-2214 VB, at 8.76 %, would also abstain because a sag was detected.
- **Status signals:** the status-channel times in the synthetic records come from the files themselves. They are not evidence of how a real protection system would behave.
- **Reproducibility:** this package publishes results, not the analytical engine, parser or verification harness. It is not an independently reproducible package.

## What is not published

The analytical engine, the COMTRADE parser and verification infrastructure, the internal acceptance gates, the classification and abstention logic, the full evidence reports, and the reproduction automation all remain private. *We publish the findings, not the factory.*

## Package contents

| File | Content |
|---|---|
| `README.md` | This summary |
| `figures/01-headline.{png,svg}` | Channel-by-channel disposition, original VolMax figure |
| `figures/02-synthetic-cc0-waveforms.{png,svg}` | Waveforms from two synthetic CC0 records |
| `figures/03-oscgrid-real-record.{png,svg}` | Two channels of the OscGrid record (CC BY 4.0; changes stated) |
| `data/verification-summary.json` | Public numeric summary of every reported value |
| `PROVENANCE.md` | Sources, input file hashes and evidence snapshot hashes |
| `RIGHTS.md` | Rights and attribution |
| `SHA256SUMS` | Checksums for every file in the package |

## Sources

- sagswell, *COMTRADE sample files*, https://github.com/sagswell/comtrade-sample-files. CC0 1.0. The publisher describes the records as synthetic.
- Evdakov A., Makoldin A., Kovalenko A., Filatova G., Yablokov A. (2025). *A Dataset of Real-World Oscillograms from Electric Power Grids* (OscGrid), v6. figshare. https://doi.org/10.6084/m9.figshare.28465427.v6. CC BY 4.0.
- Associated article: *Scientific Data* (2026), https://doi.org/10.1038/s41597-026-06587-8. It is cited for context only; no content from the article is reproduced.

© 2026 VolMax Studio Lab d.o.o. Original text and figures: All Rights Reserved. See `RIGHTS.md`.
