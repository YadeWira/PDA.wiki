# Source layout

| File or folder | What it does |
|---|---|
| `pas/pda.pas` | the command (from POA's, itself from PJA by way of PMPA) |
| `pas/pdaformat.pas` | the `.pda` file: header and payload (format 1, stored only) |
| `pas/pdapack.pas` | a whole file to a `.pda` and back, with the checks |
| `pas/pdafs.pas` | durable writes: temporary, fsync, rename, leftovers |
| `pas/pdablake3.pas` | BLAKE3 and its 128-bit form |
| `pas/pdainfo.pas`, `pas/pdainfopda.pas` | `info`, `--json` and the report's description |
| `pas/pdareport.pas`, `pas/pdasysinfo.pas` | `report` and `--version` |
| `pas/pdabench.pas`, `pas/pdaselftest.pas` | `bench` and `selftest` |
| `pas/pdaselftest.inc` | the selftest samples (written by `tools/gen_selftest.py`) |
| `pas/pdastage.pas`, `pas/pdathread.pas`, `pas/pdacpu.pas`, `pas/pdaheap.pas`, `pas/pdalimits.pas` | timing by stage, threads, CPU path, heap, limits |
| `pas/tests/` | unit tests and the command's checks |
| `tests/doc/` | small documents made by `scripts/mksamples.py` |
| `tools/mkscope.py` | writes `doc/SCOPE.txt` |
| `doc/` | `CLI.md`, `FORMAT.md`, `SCOPE.txt` |
| `.github/` | CI on the six platforms |
