# Examples

## Examples
### Test samples
```
Running PALMER on the example PacBio reads the BAM file under the 'example' folder to call LINE-1 insertions on the GRCh38 genome with a 10-thread run and genotyping.
./PALMER --input $PALMER_Path/example/sample.raw.bam --workdir $DirPath/ --ref_ver GRCh38 --output sample.raw --type LINE --mode raw --chr chr19 --ref_fa $your.reference.file.path/GRCh38.fa --thread 10 --GT 1

Results (sample.raw_calls.txt, sample.raw_all_reads_output.txt, sample.raw_TSD_reads_output.txt, sample.raw_calls_genotyped.txt, and sample.raw_integrated.vcf)  from the example BAM file can also be found under the 'example' folder.
```
```
Running PALMER on the example HPRC contig bam file under the 'example' folder to call ALU insertions on the GRCh38 genome with a 10-thread run, genotyping, and keeping intermediate files.
./PALMER --input $PALMER_Path/example/sample.asm.bam --workdir $DirPath/ --ref_ver GRCh38 --output sample.asm --type ALU --mode asm --chr chr21 --ref_fa $your.reference.file.path/GRCh38.fa --thread 10 --GT 1 --intermediate 1

Results (sample.asm_calls.txt, sample.asm_all_reads_output.txt, sample.asm_TSD_reads_output.txt, sample.asm_calls_genotyped.txt, and sample.asm_integrated.vcf)  from the example BAM file can also be found under the 'example' folder.
```

### Others
```
Running PALMER on your aligned sequences on the GRCh37 reference genome to call LINE-1 insertions in chromosome 3 at positions from 200,000 to 400,000
./PALMER --input $DirPath/your.bam.file --workdir $DirPath/ --ref_ver GRCh37 --output your.output.prefix --type LINE --mode raw --chr 3 --start 200000 --end 400000 --ref_fa $your.reference.file.path/hs37d5.fa --thread (int)
```
```
Running PALMER on your aligned assembled contigs in CRAM based on the GRCh38 reference genome to call SVA insertions in chromosome 3
./PALMER --input $DirPath/your.cram.file --workdir $DirPath/ --ref_ver GRCh38 --output your.output.prefix --type SVA --mode asm --chr chr3 --ref_fa $your.reference.file.path/GRCh38.fa --thread (int)
```
```
Running PALMER on your aligned BAM to call Alu insertions in chromosome 2a of the chimpanzee genome
./PALMER --input $DirPath/your.bam.file --workdir $DirPath/ --ref_ver other --output your.output.prefix --type ALU --mode raw --chr chr2a(chr.name.based.on.your.reference.fa) --ref_fa $your.reference.file.path/your.reference.fa --thread (int)
```
```
Running PALMER on your aligned BAM to call NumtS in chromosome 5 of the chimpanzee genome
./PALMER --input $DirPath/your.bam.file --workdir $DirPath/ --ref_ver other --output your.output.prefix --chr chr5 --mode raw --ref_fa $your.reference.file.path/your.reference.fa --type CUSTOMIZED --custom_seq $your.custom_seq.file.path/Clint.mt --thread (int)
```
```
Running PALMER on your aligned BAM to call LINE-1 insertions in chromosomeX of the mouse genome
./PALMER --input $DirPath/your.bam.file --workdir $DirPath/ --output your.output.prefix --chr chrX --ref_ver other --mode raw --ref_fa $your.reference.file.path/your.reference.fa --type CUSTOMIZED --custom_seq $your.custom_seq.file.path/L1MdA_consensus.fa --TSD_finding TRUE --len_custom_seq (int) --thread (int)
```
```
A callset of non-reference L1Hs in HG002, HG003, and HG004 [a Personal Genome Project trio derived from the Genome in a Bottle (GIAB) Consortium] using PALMER is available under:
ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/analysis/PacBio_PALMER_11242017/
```
