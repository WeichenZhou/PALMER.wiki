# Quickstart

## Example 1: Raw long reads (LINE, GRCh38)

```bash
./PALMER --input $PALMER_Path/example/sample.raw.bam --workdir $DirPath/ --ref_ver GRCh38 --output sample.raw --type LINE --mode raw --chr chr19 --ref_fa $your.reference.file.path/GRCh38.fa --thread 10 --GT 1
```

## Example 2: Assembled contigs (ALU, GRCh38)

```bash
./PALMER --input $PALMER_Path/example/sample.asm.bam --workdir $DirPath/ --ref_ver GRCh38 --output sample.asm --type ALU --mode asm --chr chr21 --ref_fa $your.reference.file.path/GRCh38.fa --thread 10 --GT 1 --intermediate 1
```

## Main outputs

- `*_calls.txt`
- `*_all_reads_output.txt`
- `*_TSD_reads_output.txt`
- `*_integrated.vcf`
- `*_calls_genotyped.txt` (only when `--GT 1`)
