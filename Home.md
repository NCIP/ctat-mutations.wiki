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
* Samtools
* BCFtools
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

### RNAseq Variant Detection

##### Performance measure: 
```
TP: SNP detected by CTAT-mutations pipeline same as the reference
FP: SNP detected by CTAT-mutations pipeline but not found in the reference
FN: SNP undetected by CTAT-mutations pipeline but found in the reference
TN: 3.2e9-(TP + FP + FN) 
False Positive Rate = fp / (fp+tn)
Sensitivity = float(tp)/(tp + fn)
Positive Predictive Value = float(tp)/(tp + fp)
False Discovery Rate = 1 - PPV
```
##### Reference SNPs are known
Identifying variant calling using four methods - Reference is known
For performance benchmarking of different variant calling pipelines, we utilized high confidence variant calls for one patient - NA12878 published by the Genome in a Bottle (GIAB) consortium. We compared the performance of 4 pipelines -


1. Standard →  BWA aligner + GATK-4.0 variant caller
2. Standard-STAR →  STAR aligner + GATK-4.0 variant caller
3. Mutpip →  CTAT-mutations pipeline (based on GATK-4.0) - not filtered for RNA edits
4. Mutpip-RNA edit → CTAT-mutations pipeline with filtered RNA edits  


Finally, we excluded SNPs outside the Genome in a Bottle high confidence call regions and compared to the true positives reported by the Genome in a Bottle Consortium. We also performed a genome-based approach to variant calling for comparison.

<img src="imgs/Examples/GIAB_RNAseq/PR.png" width="350" height="300">
<img src="imgs/Examples/GIAB_RNAseq/ROC.png" width="350" height="300">
<p align="center">
<img src="imgs/Examples/GIAB_RNAseq/plot_snp_freq.png" width="500" height="400">
</p>
From the benchmarking results, we observe that the mutation pipeline with RNA edits has the highest accuracy compared to other pipelines. The accuracy statistics are given in the following table: 

|Pipeline|tp|fp|fn|sn|ppv|
|-------|--|--|--|--|---|
|Std|35839|51485|2856|0.926192014472154|0.4104140900554258|
|Std_stat|34912|18383|2000|0.9458170784568704|0.6550708321606155|
|Mutpip|34763|12639|2233|0.9396421234728078|0.7333656807729632|
|Mutpip-rnaedit|33819|7|3178|0.9141011433359462|0.9997930585939809|

In the SNP frequency histogram, we also notice that Mutpip-RNAedit has the lowest number of A--> G and T-->C 
 RNA edit conversions.

##### Reference SNPs not known
If the reference SNPs are not available, we provide a way to use exome reads as a reference.

#### Precision-Recall curve
<img src="imgs/Examples/GIAB_Exome_RNA/rna_PR.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/rnaedit_PR.png" width="350" height="300">

#### ROC curve
<img src="imgs/Examples/GIAB_Exome_RNA/rna_roc.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/rnaedit_roc.png" width="350" height="300">

#### SNP frequency
<img src="imgs/Examples/GIAB_Exome_RNA/plot_snp_freq.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/plot_snp_freq_rnaedit.png" width="350" height="300">

|Pipeline|tp|fp|fn|sn|ppv|
|-------|--|--|--|--|---|
|Mutpip|17036|2316|1466|0.9207653226678197|0.8803224472922695|
|Mutpip-rnaedit|16708|1252|1796|0.9029399048854302|0.9302895322939866|

In the absence of reference SNPs information, we compare the SNPs from the exome data to RNAseq data. 

## User support
Contact us on our google group https://groups.google.com/forum/#!forum/trinity_ctat_users