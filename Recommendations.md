# Recommendations

- Use `ncbi-blast++/2.10.0` for stable behavior.
- Set `export BLAST_USAGE_REPORT=0` in your shell environment.
- Run by chromosome in parallel to improve wall-clock runtime.
- On Slurm, match `--cpus-per-task N` with PALMER `--thread N`.
- Use genotype output (`--GT 1`) with caution; module is still under development.
- Keep `--intermediate 0` unless you specifically need intermediate files.
