The prepare function converts a `.bam` file of paired-end sequencing reads to a `.bigwig` file of Tn5 cut sites counts that are normalized for use with `maxatac predict` and `maxatac train`. This page will provide a walkthrough of different aspects of the prepare function and how they relate to ATAC-seq data processing. The maxatac prepare function requires `samtools`, `bedtools`, `pigz`, and `bedGraphToBigWig` be installed on your PATH to run.
The prepare function converts a `.bam` file (from bulk-ATAC-seq and pseudobulk single-cell ATAC-seq datasets) or a `.tsv` file (from single-cell ATAC-seq datasets) of paired-end sequencing reads to a `.bigwig` file. This `.bigwig` file contains Tn5 cut site counts that are normalized for use with `maxatac predict` and `maxatac train`. This page will provide a walkthrough of different aspects of the `prepare` function and how they relate to ATAC-seq data processing. The maxatac prepare function requires `samtools`, `bedtools`, `pigz`, and `bedGraphToBigWig` be installed on your PATH to run.

## Overview

The `maxatac prepare` function is a convenience function for users with data that has already been aligned with either `bowtie2` or `bwa-mem`. The input to `maxatac prepare` is a `.bam` file of aligned reads from bulk ATAC-seq or a scATAC-seq pseudobulk `.tsv` fragment files. The objective of `maxatac prepare` is to perform all necessary quality control filtering, PCR deduplication, signal track generation, and normalization required for `.bigwig` inputs to maxATAC.
The `maxatac prepare` function is a convenience function for users with data that has already been aligned with either `bowtie2` or `bwa-mem`. The input to `maxatac prepare` is a `.bam` file of aligned reads from bulk/pseudobulk single-cell ATAC-seq or scATAC-seq `.tsv` fragment files. The objective of `maxatac prepare` is to perform all necessary quality control filtering, PCR deduplication, signal track generation, and normalization procedures required to create appropriate `.bigwig` inputs to maxATAC.

The steps that are performed by `maxatac prepare` on bulk ATAC-seq data are also available in other formats such as:
The steps that are performed by `maxatac prepare` on bulk/pseudobulk single-cell ATAC-seq data are also available in other formats such as:

1) [snakeATAC](https://github.com/tacazares/snakeATAC), a snakemake pipeline for ATAC-seq to process data from SRA. This workflow covers data download from SRA with alignment.
2) A [common workflow language](https://github.com/Barski-lab/workflows/blob/master/devel/miraldi/atacseq-pe-bowtie2.cwl) pipeline for ATAC-seq. This workflow covers data processing from `.fastq` files.
3) A [simple](https://github.com/MiraldiLab/maxATAC_data/blob/main/scripts/ATAC/ATAC_bowtie2_pipeline.sh) shell script that covers data processing from `.fastq` files to read-depth normalized signal tracks. Users will need to use `maxatac normalize` to generate a min-max normalized signal track for input into `maxatac predict`.

In the case of scATAC-seq fragment files, the original CellRanger fragment files should be used with `maxatac prepare`, as opposed to fragment files that have been processed by cut site.

### Output files

There are multiple output files from the `maxatac prepare` function. The main output that will be used for maxATAC ends with `minmax01.bw` and is the file that has been min-max normalized and blacklisted.
@@ -31,7 +33,7 @@ There are multiple output files from the `maxatac prepare` function. The main ou

* `-i`, `--input`:The input file to be processed. The input file can be either:

`.bam`: Bulk ATAC-seq BAM file.
`.bam`: Bulk/pseudobulk single-cell ATAC-seq BAM file.

`.tsv`: 10X scATAC fragments file. Must end in `.tsv` or `.tsv.gz`.

Footer
