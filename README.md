# DRA2024 — Open-Sora GPU power measurements

Oscilloscope recordings of the power drawn by an NVIDIA RTX 4090 while running Open-Sora v1.2 text-to-video inference, collected at the ELITE Grid Lab, University of Alberta (Oct–Nov 2024).

This repository restores the dataset previously hosted at `github.com/violetrevolution/DRA2024`.

## Contents

- `2024-10-28/` … `2024-11-29/` — one folder per measurement day
  - `*_ALL.csv.gz` — Tektronix MSO58B export: CH2 current (A), CH3 voltage (V), MATH2 power (W); 80 µs sample interval
  - `*.png` — power plots; `*.mp4` — generated videos; `log` / `Log` — inference console logs
- `code/` — plotting and energy analysis scripts
- `dockers and prompts.txt` — Docker commands and prompt list
- `NOTES_original.md` — notes on the run naming and failed runs

## Reading a trace

The CSVs are gzip-compressed; pandas reads them directly:

```python
import pandas as pd
df = pd.read_csv("2024-11-12/SORA_Long1_002_ALL.csv.gz", skiprows=15, header=1, low_memory=False)
```

The scripts in `code/` point to the original `.csv` paths; change the path to the `.csv.gz` file.

## License

The data in this repository are released under [CC BY 4.0](LICENSE).
