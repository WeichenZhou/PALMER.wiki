# Output Files

- `sample_calls.txt`: summary of non-reference insertion calls
- `sample_all_reads_output.txt`: all potential supporting reads (HC and non-HC)
- `sample_TSD_reads_output.txt`: high-confidence TSD-supported reads
- `sample_calls_genotyped.txt`: call summary with genotype fields (`--GT 1` only)
- `sample_integrated.vcf`: integrated VCF output

When TSD finding is enabled, calls without HC TSD-supported reads are marked as `LowConf`; otherwise `PASS`.
