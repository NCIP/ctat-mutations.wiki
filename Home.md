# Overview
**CTAT-mutations** is a variant calling pipeline focussed on detecting mutations from expressed RNA sequencing data. It integrates GATK Best Practices along with various filtering databases such as RADAR, dbSNP, RediPortal and COSMIC. We use CRAVAT to filter cancer specific SNPs.

Most genomic variation detection is performed on whole exome and Whole Genome (WGS) and whole exome (WXS) DNA-sequencing data. Alternatively, RNA-Sequencing data would be ideal for variant discovery due to its lower cost and limited biases, along with the ability to interpret gene expression levels, RNA-editing, and alternative splicing detection. Challenges with RNA-Seq lie in its complexity.

The following flowchart is a simplified visualization of the steps performed in the CTAT-Mutation Pipeline. The RNA labeled steps represent the CTAT-Mutation pipeline workflow for RNA-Seq data. The WXS labeled steps represent the steps performed outside of the CTAT-Mutation pipeline on WXS data. The WXS data is used for performance benchmarking purposes in order to assess the accuracy of the pipeline’s variant calling and filtering on RNA-Seq data, in the absence of true reference SNPs.

<p align="center">
<img src="imgs/flowchart.png" width="600" height="750">
</p>

## Requirements 
* Python-3.4 or higher/ Anaconda-3.5.1 or higher
* Javascript 1.8.x
* Samtools-1.3
* BCFtools-1.8
* GATK-4.1
* STAR Aligner
* PICARD Tools 
* CRAVAT
* Tabix

## Installing CTAT-mutations

The CTAT-mutations pipeline requires the CTAT-mutations software and companion genomic data resources. See our [instructions for installing CTAT-mutations](CTAT-mutations-installation) for details.

### Running the CTAT-mutations pipeline

Once CTAT-Mutation has successfully been installed along with the obligatory Genome Library, CTAT-Mutation Pipeline can be ran using the following commands. CTAT-Mutations is a Python program and should be invoked using Python-3.4 or newer.  

``` 
   python /path/to/ctat_mutations \
   --left    : Path to the location of the Right paired end RNA-Seq Fastq file.
   --right   : Path to the location of the Left paired end RNA-Seq Fastq file. 
   --out_dir : Name to be given to the directory in which CTAT-Mutation outs will 
               be placed. 
``` 
As **inputs**, CTAT-mutation requires RNA-Seq reads in the form of a right and left **paired-end** FASTQ files, along with an **output directory name** in which to output the pipeline products. 

### Example 
A small [sample data](https://data.broadinstitute.org/Trinity/CTAT/mutation/ctat_mutation_demo.tar.gz) set is available for testing purposes.The pipeline can be ran on the sample data set by running the following commands:

``` 
   python /path/to/ctat_mutations \
   --left reads_1.fq \
   --right reads_2.fq \
   --out_dir varcalling.outdir \
``` 

### Output

**cancer.tab** - This is primary output file of this pipeline which contains the prioritized set of cancer variants detected in the sample.  Documentation is provided for all [output files and formats](output-files-and-formats).

The CTAT-Mutation outputs many intermediate files as it moves along the pipeline, the final output files include **cancer.vcf** and **cancer.tab**. Cancer.vcf is a specially formatted file (VCF version 4.0) for recording genetic variations containing the meta-information followed by many lines of data indicating variants, their locations, and additional annotation information. Cancer.tab is a tab-delimited file that contains the variant information in a user-friendly format. 

### Performance Benchmarking

#### Datasets
For our experiment, we chose the GM12878 cell line, also known as the **Genome in the Bottle** dataset. For this data set, the RNA is sequenced to a depth of 80 million. The reads are 150-bp paired-end reads sequenced using Illumina NextSeq (SRA accession - SRS2267720). 

The dataset has the following advantages :
1. The transcriptome, exome, and whole genome of these samples have been deeply sequenced and allow accurate identification of variants from RNA and DNA of the same individual

2. The matched RNA and DNA samples enable verification of RNA SNP calls because they can be compared to variation present in the DNA the GM12878 cell line has been extensively studied, and SNPs detected in its genome have been continuously deposited into dbSNP, making it a good candidate set for evaluating the precision and sensitivity of the CTAT-mutations pipeline.

RNAseq reads:
```
https://www.ncbi.nlm.nih.gov/sra/?term=SRR5665260 
```
High Confidence Regions:
```
https://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/release/NA12878_HG001/latest/GRCh37/HG001_GRCh37_GIAB_highconf_CG-IllFB-IllGATKHC-Ion-10X-SOLID_CHROM1-X_v.3.3.2_highconf_nosomaticdel.bed
```
Reference SNPs: 
```
https://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/release/NA12878_HG001/latest/GRCh37/HG001_GRCh37_GIAB_highconf_CG-IllFB-IllGATKHC-Ion-10X-SOLID_CHROM1-X_v.3.3.2_highconf_PGandRTGphasetransfer.vcf.gz
```
Exome bam file (when Exome is used as a reference):
```
ftp://ftp-trace.ncbi.nih.gov/giab/ftp/data/NA12878/Garvan_NA12878_HG001_HiSeq_Exome/project.NIST_NIST7035_H7AP8ADXX_TAAGGCGA_1_NA12878.bwa.markDuplicates.bam
```

#### Performance measures: 
```
TP (True Positive): SNP detected by CTAT-mutations pipeline same as the reference
FP (False Positive): SNP detected by CTAT-mutations pipeline but not found in the reference
FN (False Negative): SNP undetected by CTAT-mutations pipeline but found in the reference
TN (True Negative): 3.2e9-(TP + FP + FN) 
False Positive Rate = fp / (fp+tn)
Sensitivity = float(tp)/(tp + fn)
Positive Predictive Value = float(tp)/(tp + fp)
False Discovery Rate = 1 - PPV
```
The Precision-Recall(PR) curves and Receiver Operating(ROC) curves are plotted at a minimum coverage threshold of 1, 3, 5, 10 and 20. Each of the minimum coverage is filtered at read depth of 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 20, 30, 40, 50 and 60 to obtain the final plots. We also compare the SNP frequencies of 'A:G', 'T:C', 'G:C', 'C:A', 'G:A', 'C:T', 'T:G', 'C:G', 'G:T', 'A:T', 'A:C' and 'T:A' conversions to access the accuracy of different pipelines.
 
#### Analysis
##### Reference SNPs are known
In this analysis, we ran four different pipelines for the performance benchmarking of the variant calling process.

1. Standard →  BWA aligner + GATK-4.0 variant caller
2. Standard-STAR →  STAR aligner + GATK-4.0 variant caller
3. Mutpip →  CTAT-mutations pipeline (based on GATK-4.0) - not filtered for RNA edits
4. Mutpip-RNA edit → CTAT-mutations pipeline with filtered RNA edits 

After running each pipeline, we excluded the SNPs that did not lie in the high confidence regions specified by GIA consortium. We utilized the Reference SNPs from GIAB consortium as a reference to the variant calls of the above-mentioned pipelines.

Here, we have shown the performance comparison of the four pipelines at a read depth of 10. We observe that STAR aligner (Standard-STAR) provides better accuracy than BWA aligner (Standard pipeline). Additionally, the accuracy of CTAT-mutations increases with the filtering through RNA-editing databases.

<img src="imgs/Examples/GIAB_RNAseq/ROC.png" width="350" height="300" alt='PR curve'>
<img src="imgs/Examples/GIAB_RNAseq/PR.png" width="350" height="300" title='ROC curve'>

The summary statistics are given in the following table: 

|Pipeline|tp|fp|fn|sn|ppv|
|-------|--|--|--|--|---|
|Std|35839|51485|2856|0.926192014472154|0.4104140900554258|
|Std_stat|34912|18383|2000|0.9458170784568704|0.6550708321606155|
|Mutpip|34763|12639|2233|0.9396421234728078|0.7333656807729632|
|Mutpip-rnaedit|33819|7|3178|0.9141011433359462|0.9997930585939809|

Similarly, in the SNP frequency histogram, we notice that the Mutpip-RNAedit has the lowest number of A--> G and T-->C 
 RNA edit conversions.
<p align="center">
<img src="imgs/Examples/GIAB_RNAseq/plot_snp_freq.png" width="500" height="400">
</p>

##### Exome as Reference
In this section, we accessed the accuracy of our pipeline for the case where true reference SNPs are not available by alternatively using Exome Reads (or bam) as a reference. We run the Exome alignment through GATK pipeline and only include the SNPs called in the exonic region for our benchmarking analysis. The plots are generated in the similar manner as shown previously in the above section.

#### Precision-Recall curve
<img src="imgs/Examples/GIAB_Exome_RNA/rna_PR.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/rnaedit_PR.png" width="350" height="300">

#### ROC curve
<img src="imgs/Examples/GIAB_Exome_RNA/rna_roc.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/rnaedit_roc.png" width="350" height="300">

The summary statistics for plot construction is given in the following table : 

|Pipeline|tp|fp|fn|sn|ppv|
|-------|--|--|--|--|---|
|Mutpip|17036|2316|1466|0.9207653226678197|0.8803224472922695|
|Mutpip-rnaedit|16708|1252|1796|0.9029399048854302|0.9302895322939866|

#### SNP frequency
<img src="imgs/Examples/GIAB_Exome_RNA/plot_snp_freq.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/plot_snp_freq_rnaedit.png" width="350" height="300">

Similar to the previous section, we notice that CTAT-mutpip does a better job at filtering RNA-editing SNPs and provides a better accuracy.


## User support
Contact us on our google group https://groups.google.com/forum/#!forum/trinity_ctat_users