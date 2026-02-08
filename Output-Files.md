# Output Files

## Output 
We have several outputs: `sample_calls.txt`, `sample_all_reads_output.txt`, `sample_TSD_reads_output.txt`, and `sample_integrated.vcf`. If you required the genotyping module with "--GT 1", then there will be a fifth output `sample_calls_genotyped.txt`.

`sample_calls.txt` is the summary for all non-reference insertion calls.

`sample_all_reads_output.txt` lists all potential supporting reads (including HC and non-HC) with columns: cluster_id, type, read_name, read_name.info, whole_insertion_seq. When TSD finding is not enabled, all reads will be here.

`sample_TSD_reads_output.txt` contains only the high confidence (HC) supporting reads (SRs) with cluster_id, read_name, read_name.info, TSD/TransD/26mer fields, and whole insertion sequence. When TSD finding is not enabled, no reads will be here.

`sample_calls_genotyped.txt` contains the summary for all non-ref insertion calls with extra genotype information.

`sample_integrated.vcf` contains integrated information from the above files in VCF format. Calls lacking any HC TSD-supported read are marked with FILTER `LowConf` (only when TSD finding is enabled); otherwise FILTER is `PASS`.
