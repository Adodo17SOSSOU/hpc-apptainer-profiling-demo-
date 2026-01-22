# Apptainer HPC Profiling & Optimization Demo

This repository demonstrates a minimal, reproducible workflow using
Apptainer (Singularity) to profile and optimize a scientific computing kernel.

## Context
- Local development under WSL2 (Ubuntu)
- Apptainer container built via debootstrap
- Python + NumPy/SciPy
- Profiling with cProfile and line_profiler

## Content
- `baseline.py`: naive Python implementation (double loop)
- `optimized.py`: vectorized NumPy implementation (BLAS-backed)
- `hpc_ia_demo.def`: Apptainer definition file
- `profiles/`: profiling outputs

## Results
| Version     | Time (s) |
|------------|----------|
| Baseline   | ~4.0     |
| Optimized  | ~0.045   |

Speedup: ~90x (validated by checksum)

## Usage
```bash
apptainer build hpc_ia_demo.sif hpc_ia_demo.def
apptainer exec hpc_ia_demo.sif python3 baseline.py
apptainer exec hpc_ia_demo.sif python3 optimized.py
