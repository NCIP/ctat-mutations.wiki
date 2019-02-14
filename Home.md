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


For performance assessment, please visit [Preformance Assessment](Performance-Assessment) page.
### Performance Assessment

## User support
Contact us on our google group https://groups.google.com/forum/#!forum/trinity_ctat_users