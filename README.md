# MCC-LSK1604-ZN-Control

Siemens TIA Portal V18 project (`MCC-LSK1604-ZN-Control`).

## Requirements

- **Siemens TIA Portal V18** (project version `18.0.1.0`)

## Repository Structure

| Path | Description |
| --- | --- |
| `MCC-LSK1604-ZN-Control.ap18` | TIA Portal V18 project file |
| `System/` | Core project database (`PEData.plf`, `PEData.idx`) |
| `AdditionalFiles/PLCM/` | Additional PLC archive data |
| `Vci/` | Version Control Interface database (`Vci.db`) |
| `XRef/` | Cross-reference database (`XRef.db`) |
| `.gitignore` | Excludes generated cache, log, temp, lock, and backup files (`Logs/`, `TMP/`, `IM/`, `*.lck`, `*.lock`, `*.bak`, `~$*`) |

## Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/Khalili-abderrahmane/MCC-LSK1604-ZN-Control.git
   ```
2. Open `MCC-LSK1604-ZN-Control.ap18` in **Siemens TIA Portal V18** (Update 1 / `18.0.1.0` or compatible).
3. TIA Portal will automatically regenerate ignored cache and index directories (`IM/`, `Logs/`, `TMP/`) as needed.

## Notes on Version Control

Close the project in TIA Portal before committing or pulling changes so lock files are removed and `System/PEData.plf` is flushed cleanly. Because TIA Portal stores project data primarily in binary files, avoid editing the same project concurrently on separate branches.
