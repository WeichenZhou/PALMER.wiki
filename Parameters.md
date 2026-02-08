# Parameters

## Required

- `--input`: aligned long-read BAM/CRAM path
- `--workdir`: working directory (must end with `/`)
- `--ref_ver`: `hg19`, `GRCh37`, `GRCh38`, or `other`
- `--ref_fa`: indexed reference FASTA
- `--type`: `LINE`, `ALU`, `SVA`, `HERVK`, or `CUSTOMIZED`
- `--mode`: `raw` or `asm`
- `--chr`: target chromosome (`ALL` available but not recommended)

## Optional (commonly used)

- `--start` / `--end`: interval run
- `--thread`: worker count
- `--mapq`: minimum MAPQ (default `10`)
- `--GT`: `0` or `1` (genotyping under development)
- `--output`: output prefix
- `--intermediate`: `0` delete intermediates, `1` keep
- `--custom_seq`: fasta for `CUSTOMIZED` mode
- `--TSD_finding`: required for some `CUSTOMIZED` workflows
- `--len_custom_seq`: required with `--TSD_finding TRUE` for `CUSTOMIZED`
- `--L_len`: minimum LINE-1 aligned length
