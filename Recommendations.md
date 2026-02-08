# Recommendations

## Recommendation (VERY IMPORTANT)

* Please use ncbi-blast++/2.10.0 for better efficiency than other versions. Otherwise, please use `export BLAST_USAGE_REPORT=0` and add it to your shell config (.bashrc / .zshrc) for persistent behavior.
* Resource: to run PALMER on chr1/GRCh38, calling would cost ~24 CPU hours (LINE-1/GRCh37), ~28 CPU hours (Alu), or ~4 CPU hours (SVA), for 8 GB running memory minimum.

* Please run PALMER in parallel in separate chromosomes.
* Recommended for a single-node run: Use --cpus-per-task=N in sbatch (or srun if launching via srun) to reserve N cores; Run PALMER with `--thread N` to actually use those N cores.
* Keep --ntasks-per-node=1 for a single PALMER process in your Slurm job; increase --ntasks-per-node only if you intend to run multiple independent PALMER jobs on different chromosomes simultaneously (each with its own --thread limit and matching --cpus-per-task request).

* By using CLR (Continuous Long Reads) from a ~50x coverage PacBio genome, we recommend a cutoff for high-confidence calls as `≥1 confident TSD supporting reads` and `≥5 (10% of the average coverage) other potential supporting reads`.
* Currently, the genotyping module is still under development, so please use the information from genotypes to set a reasonable cutoff for germline and somatic insertion signals. 

* By default, all the intermediate files will now be deleted after the run finishes. If you want to retain the intermediate files for other usages, please be cautious that `the number of files` will be very large.
