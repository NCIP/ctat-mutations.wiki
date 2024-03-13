# Calling Variants from Single Cell Transcriptomes

Our current approach for detecting variants and mutations in single cells involves running CTAT-Mutations on all reads, identifying variants, and then identifying the cells expressing reference or alternate allelic variants.

## Running CTAT-Mutations with single cell transcriptome data

Before running single cell RNA-seq through CTAT-Mutations, the names of the reads should be encoded with cell barcode and UMI information in the following format:

    cellbarcode^UMI^read_name

If you have 10xGenomics reads in a ubam format, you can convert to fastq format with the above read name encoding using this script: [10x_ubam_to_fastq.py](https://github.com/TrinityCTAT/CTAT-LR-fusion/blob/main/util/sc/10x_ubam_to_fastq.py)


Then, run CTAT-Mutations using this fastq file as input along with the command-line flag '--is_single_cells'


