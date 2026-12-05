# Provenance

## Study status

- **Status:** EXPLORATORY S0. Not independently reviewed or formally ratified.
- **Snapshot:** a frozen private VolMax workbench snapshot (November 2026). No new experiments were run for this package. The private source was not modified.
- **Public numbers:** every number here was transcribed from the frozen evidence reports listed below and cross-checked against them on 2026-12-05.

## Frozen evidence reports (private; hashes only)

| Record | SHA-256 of evidence report |
|---|---|
| PQM-11_VSD-HARMONICS | `11f50d7ff66fb38617ad56ee2b368d1ebc3794570c19d24b9890f7f0f4663251` |
| FDR-2214_AG-FAULT | `0f62970c719360b3f11286326ed2a43e32390b072d47f10fb18e12490245ecae` |
| PQM-07_SAG-68PCT | `1fc21bc20a470528e2ebf563de5c913d70da8366c3daacc4a0b838da0bd673bf` |
| PQM-22_MCC-SAG-865 | `fce61eb49c40231199d5236f0e5f6ce92d2a3616c8c41c85e9d46895135facbc` |
| OscGrid 401eab5ab369f230eee264121df0d6eb | `99c8f96635d9b6d19a34aba56a26aada1942094bdc85ccfd6b6c259740914723` |

These hashes let VolMax show later that the published numbers came from these exact reports. The reports themselves are not published.

## Input records

### Synthetic reference records

- **Source:** sagswell, *COMTRADE sample files* (https://github.com/sagswell/comtrade-sample-files), CC0 1.0.
- **Publisher's description:** model-generated, not recorded on any real network; names are illustrative.
- **Hash recorded in the evidence report:** `FDR-2214_AG-FAULT.cfg`: SHA-256 `0e8c5d4216363dcdca8ce1cccae961b96cffb71c87c0f3ce8de70ea56caf7a54`.
- **Hash recorded in the evidence report:** `FDR-2214_AG-FAULT.dat`: SHA-256 `83ba21dd85a2f96b204182d2f8a6b521f4f9f983ca18986cd294653ef7611005`.

### Real anonymized record

- **Source:** OscGrid v6, figshare, https://doi.org/10.6084/m9.figshare.28465427.v6, CC BY 4.0.
- **Archive:** `4000hz_sampling.7z`, 35,789 bytes, SHA-256 `a79a64645339ca2f27e4520b5956fdc19bfb827d2fea6c0ff00490b30344323a`.
- **Record file:** `401eab5ab369f230eee264121df0d6eb.cfg`, SHA-256 `5c7c7e5824beb013f2854b8d155a3ea3670faaa0a8412e8a81c7b9e160f7f021`.
- **Record file:** `401eab5ab369f230eee264121df0d6eb.dat`, SHA-256 `02aade5f150a8754cc4b27cdc592fa9438e39d2c1f6704d2cb1d1c14397dd5ed`.
- **Selection:** one of the two records in the archive, chosen to illustrate stationary and abstaining channels in a single file. It is not a random sample.

## Figures

- **`01-headline`:** an original VolMax figure drawn from `data/verification-summary.json`.
- **`02-synthetic-cc0-waveforms`:** plotted directly from the CC0 COMTRADE files using their declared a·x + b channel scaling.
- **`03-oscgrid-real-record`:** two of six channels plotted from the OscGrid files using their declared channel scaling. VolMax added annotations. The values are normalized and carry no calibration.
