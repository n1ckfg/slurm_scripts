# Slurm Scripts Architecture

A small collection of Bash helpers for submitting and allocating GPU/CPU jobs on a Slurm cluster (using `def-example` account placeholders and `~/` virtualenvs). The repository is plain shell with no build system or application source; each script is a thin wrapper that combines resource directives, environment activation, directory selection, and one execution command.

## 1. Overview

Scripts fall into four roles: batch wrappers (`run_latk_*.sh`), interactive allocations (`run_salloc_*.sh`), environment probes (`run_activate_*.sh`), and a setup sequence (`vox2vox_setup.sh`). `STYLE.md` documents the conventions: `run_` prefix, `#!/bin/bash`, `#SBATCH` headers, `salloc` requests, `source ~/<env>/bin/activate`, and `srun` execution. External project code lives outside this repository.

## 2. Core Components

### 1. Batch Training Submissions (`run_latk_ml_003*.sh`)

- `run_latk_ml_003.sh` — `gpu:v100:1`, 8 CPUs, 30G, 168 h; activates `~/Example`; runs `srun bash train64.sh` in `/home/$USER/latk_ml_003`.
- `run_latk_ml_003_64.sh`, `run_latk_ml_003_128.sh`, `run_latk_ml_003_256.sh` — `gpu:a100:1`, 12 CPUs, 50G, 168 h; activate `~/Test`; run `train64.sh`/`train128.sh`/`train256.sh` in `/home/$USER/scratch/latk_ml_003`.
- All use `--nodes=1`, `--tasks-per-node=1`, `--account=def-example`, mail directives, and commented `#cp` lines for optional staging to `$SLURM_TMPDIR`.

### 2. Batch Binvox Submissions (`run_latk_binvox_*.sh`)

- `run_latk_binvox_1.sh` — CPU job (3 CPUs, 30G, 168 h); activates `~/Example`; `srun bash test.command latk256 256` in `/home/$USER/projects/def-example/n1ckfg/latk_binvox`.
- `run_latk_binvox_2.sh` — CPU job (12 CPUs, 50G, 168 h); activates `~/Test`; same command in `/home/$USER/latk_binvox`.

### 3. Interactive Allocations (`run_salloc_1.sh`, `run_salloc_2.sh`, `run_salloc_3.sh`)

- `run_salloc_1.sh` — `salloc` for any GPU (`--gres=gpu:1`, 8 CPUs, 30G), with commented V100 and CPU-only variants; activates `~/Example`.
- `run_salloc_2.sh` — one A100 (6 CPUs, 256G), with commented smaller variants; activates `~/Test`.
- `run_salloc_3.sh` — CPU-only (4 CPUs, 20G); activates `~/Test`.

### 4. Environment and Setup Helpers (`run_activate_Example.sh`, `run_activate_OldTF.sh`, `vox2vox_setup.sh`)

- `run_activate_Example.sh`, `run_activate_OldTF.sh` — activate `~/Example` or `~/OldTF` and print `python --version`.
- `vox2vox_setup.sh` — activates `~/PT3`, requests a 2 h GPU `salloc` (1 task, 4 CPUs, 12G, 1 GPU), changes to `~/vox2vox-pytorch`, and runs `pip install --no-index -r requirements.txt`.

### 5. Style Guide (`STYLE.md`)

- Documents naming, shebang, `#SBATCH` headers, GPU `--gres`, `srun`, `salloc` variants, post-allocation setup, and minimal activation scripts.

## 3. Data Flow

Scripts are linear and independent; there is no shared library or inter-script invocation.

```mermaid
graph TD
    A[run_latk_binvox_*.sh] --> B[#SBATCH request]
    C[run_latk_ml_003*.sh] --> B
    B --> D[sbatch scheduler]
    D --> E[source virtualenv]
    E --> F[cd project directory]
    F --> G[srun train*.sh / test.command]
    H[run_salloc_*.sh] --> I[salloc interactive]
    I --> J[source virtualenv]
    K[vox2vox_setup.sh] --> I
    K --> L[cd + pip install -r requirements.txt]
    M[run_activate_*.sh] --> N[source virtualenv + python --version]
```

## 4. Repository Layout

```
slurm_scripts/
├── .gitignore                    # ignores .DS_Store
├── STYLE.md                      # Slurm script conventions
├── run_activate_Example.sh       # activate ~/Example, print Python version
├── run_activate_OldTF.sh         # activate ~/OldTF, print Python version
├── vox2vox_setup.sh              # allocate GPU, activate ~/PT3, pip install
├── run_salloc_1.sh               # interactive GPU allocation + ~/Example
├── run_salloc_2.sh               # interactive A100 allocation + ~/Test
├── run_salloc_3.sh               # interactive CPU allocation + ~/Test
├── run_latk_binvox_1.sh          # batch binvox job (projects path)
├── run_latk_binvox_2.sh          # batch binvox job (home path)
├── run_latk_ml_003.sh            # batch V100 job, train64.sh
├── run_latk_ml_003_64.sh         # batch A100 job, train64.sh
├── run_latk_ml_003_128.sh        # batch A100 job, train128.sh
└── run_latk_ml_003_256.sh        # batch A100 job, train256.sh
```

## 5. Build / Run / Usage

No build step or package definitions exist. Batch wrappers are submitted with `sbatch`; interactive scripts are run directly, e.g.:

```bash
sbatch run_latk_ml_003.sh
bash run_salloc_1.sh
bash vox2vox_setup.sh
```

Scripts reference external directories and entry points (`train*.sh`, `test.command`, `requirements.txt`) not present here.

## 6. Constraints & Limitations

- Paths, accounts (`def-example`), emails, and environment names (`Example`, `Test`, `OldTF`, `PT3`) are placeholders and must be edited before reuse.
- `run_activate_Example.sh`, `run_activate_OldTF.sh`, and `vox2vox_setup.sh` lack the `#!/bin/bash` shebang recommended by `STYLE.md`.
- No error handling (`set -e`), logging, job arrays, or cleanup logic; activation in interactive scripts happens before `salloc`.
- No tests or CI configuration exist in the repository.
