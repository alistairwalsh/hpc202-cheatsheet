---
layout: default
title: HPC202 Quick Reference
---

# HPC202 — Getting Started with HPC using Slurm
*Quick Reference Cheat Sheet — Intersect Australia*

---

## The HPC Workflow

```
Login → Transfer files in → Test → Write job script → Submit → Check output → Transfer files out
```

---

## Essential Slurm Commands

| Command | What it does |
|---------|-------------|
| `sbatch myjob.sl` | Submit a job |
| `squeue --me` | List your jobs |
| `squeue -j <jobid>` | Status of a specific job |
| `scancel <jobid>` | Cancel a job |
| `squeue --me --long` | Full job status |

### Job states
- **PD** — Pending (in queue)
- **R** — Running
- **CG** — Completing
- **CD** — Completed

---

## Anatomy of a Job Script

```bash
#!/bin/bash

# ── Scheduler directives ──────────────────────────────────
#SBATCH --account=do18           # Your project code
#SBATCH --ntasks=1               # Number of CPUs
#SBATCH --mem=500M               # Memory (MB/GB/TB)
#SBATCH --time=00:10:00          # Max walltime d-hh:mm:ss
#SBATCH --partition=work         # Queue name
#SBATCH --export=None            # ⚠️ ALWAYS include this!
#SBATCH --output=/abs/path/to/slurm_output/slurm-%j.out

# ── Debug header ──────────────────────────────────────────
echo Running on `hostname`
echo Time is `date`
echo

# ── Load modules ──────────────────────────────────────────
module load python3/3.12.1
module list                      # Always list loaded modules!
echo

# ── Path variables ────────────────────────────────────────
working_dir=/home/abc123/project/
script=${working_dir}analyse.py
input_file=${working_dir}data/input.csv
result_file=${working_dir}results/result-${SLURM_JOB_ID}.txt

echo Working dir: $working_dir
echo Input:       $input_file
echo Output:      $result_file
echo

# ── Do the work ───────────────────────────────────────────
python3 $script $input_file > $result_file

echo
echo Finished at `date`
```

---

## The Three Golden Rules

### 1. Always use `#SBATCH --export=None`
Prevents your login environment (aliases, modules, env vars) from leaking into the job.
Without this, jobs can fail in ways you can't reproduce. **This is the most important directive.**

### 2. Always use absolute paths
```bash
# ❌ Bad — fragile, depends on where you submitted from
python3 analyse.py data/input.csv

# ✅ Good — works from anywhere
working_dir=/home/abc123/project/
python3 ${working_dir}analyse.py ${working_dir}data/input.csv
```

### 3. Always run `module list` in your job script
Module issues are the #1 source of HPC failures. Know what was loaded when the job ran.

---

## Three Ways to Harness HPC

### Serial — one after another
```bash
for input_file in ${input_dir}large-inflammation-*.csv
do
    echo Doing $input_file
    python3 $script --$action $input_file >> $result_file
done
```

### Trivially Parallel — all at once with `&` + `wait`
```bash
#SBATCH --ntasks=12
#SBATCH --mem=6G

for input_file in ${input_dir}large-inflammation-*.csv
do
    echo Doing $input_file
    python3 $script --$action $input_file >> $result_file &  # & = run in background
done
wait  # ⚠️ Always pair & with wait
```
**When is a task trivially parallel?** Could you randomise the loop order and still get the same result? If yes → trivially parallel.

### Parallelised Program — software handles it internally
```bash
#SBATCH --ntasks=12
#SBATCH --mem=6G

# Pass $SLURM_NTASKS so you only change the directive at the top
python3 $script $SLURM_NTASKS --$action $output_dir ${input_dir}*.csv > $result_file
```
Use `$SLURM_NTASKS` — change CPUs in one place only.

---

## Node Types

| Node | Role | You interact? |
|------|------|--------------|
| **Login** | Where you land via SSH | ✅ Yes — but don't run jobs here! |
| **Head** | Manages scheduler | ❌ Only via Slurm commands |
| **Compute** | Where jobs actually run | ❌ Managed automatically |

---

## Environment Modules

```bash
module avail                     # List available software
module avail python              # Search for python modules
module load python3/3.12.1       # Load a module
module list                      # Show loaded modules
module unload python3/3.12.1     # Unload a module
module purge                     # Unload everything
```

---

## Transferring Files

```bash
# Download directly to HPC
wget https://example.com/data.tar.gz

# Upload from your computer to HPC
scp localfile.csv username@hpc.example.edu:~/project/data/

# Download from HPC to your computer
scp username@hpc.example.edu:~/project/results/output.csv ./

# Interactive transfer
sftp username@hpc.example.edu
```

---

## Memory & Time Reference

| Value | Meaning |
|-------|---------|
| `--mem=500M` | 500 megabytes |
| `--mem=4G` | 4 gigabytes |
| `--time=01:00:00` | 1 hour |
| `--time=0-12:00:00` | 12 hours |
| `--time=2-00:00:00` | 2 days |

**You're only charged for what you use** — jobs ending early are fine.

---

## Useful Slurm Variables Inside Your Job

| Variable | Contains |
|----------|----------|
| `$SLURM_JOB_ID` | Unique job ID |
| `$SLURM_NTASKS` | Number of CPUs requested |
| `$SLURM_JOB_NAME` | Job name |
| `$SLURM_SUBMIT_DIR` | Directory job was submitted from |

---

## Quick Debugging Checklist

When your job fails or gives wrong results:

1. **Check the output file** — `cat slurm-<jobid>.out`
2. **Check if an error file exists** — `slurm-<jobid>.err`
3. **Did you use `--export=None`?**
4. **Are your paths absolute?**
5. **Did you check `module list` output in the job log?**
6. **Did the output/results directory exist before submitting?**
7. **Is your `#SBATCH --output` path correct and the directory present?** (if wrong, output is silently lost)

---

## When NOT to Use HPC

- Software requires a GUI
- Interactive programs (need to respond while running)
- Huge data transfers that outweigh compute savings
- Non-parallelisable single-threaded tasks
- Quick one-off calculations that run fine on your laptop

---

## Gadi Access (NCI)
Researchers at [Intersect member universities](https://intersect.org.au/commercial/members/) can access the [Gadi supercomputer](https://nci.org.au/our-systems/hpc-systems/) at no cost.

---

*Based on [HPC202 — Getting started with HPC using Slurm](https://intersectaustralia.github.io/training/HPC202/) by Intersect Australia*
