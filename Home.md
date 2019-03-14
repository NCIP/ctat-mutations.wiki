# Overview
**CTAT-Mutations Pipeline** is a variant calling pipeline focussed on detecting mutations from RNA sequencing (RNA-seq) data. It integrates GATK Best Practices along with downstream steps to annotate, filter, and prioritize cancer mutations. This includes leveraging the RADAR and RediPortal databases for identifying likely RNA-editing events, dbSNP for excluding common variants, and COSMIC to highlight known cancer mutations.  Finally, CRAVAT is leveraged to annotate and prioritize variants according to likely biological impact and relevance to cancer.

The CTAT Mutations pipeline is one of the components of the [Trinity Cancer Transcriptome Analysis Toolkit (CTAT)](https://github.com/NCIP/Trinity_CTAT/wiki), complementing other functionality that leverages RNA-Seq data for characterizing cancer transcriptomes, including identification of fusion transcripts, copy number variations from tumor single cell transcriptomes, among other analyses.

Our CTAT-Mutation pipeline aims to make mutation discovery from rna-seq data as easy as possible, requiring only the rna-seq reads as input, and generating summary reports and visualizations to help guide you to the most meaningful findings.

>todo: add flowchart for ctat-mutation rna pipe

The following flowchart is a simplified visualization of the steps performed by the CTAT-Mutation Pipeline. 

## Installing CTAT-mutations

The CTAT-mutations pipeline requires the CTAT-mutations software and companion genomic data resources. See our [instructions for installing CTAT-mutations](CTAT-mutations-installation) for details.

### Running the CTAT-mutations pipeline

Once CTAT-Mutation has successfully been installed along with the obligatory CTAT Genome Library, CTAT-Mutation Pipeline can be ran using the following command. 

``` 
   python /path/to/ctat_mutations \
   --left    : Path to the location of the left (ie. /1) paired end RNA-Seq Fastq file.
   --right   : Path to the location of the right (ie, /2) paired end RNA-Seq Fastq file. 
   --out_dir : Name to be given to the directory in which CTAT-Mutation outputs will 
               be placed. 
``` 
As **inputs**, CTAT-mutation requires RNA-Seq reads in the form of a right and left **paired-end** FASTQ files, along with an **output directory name** in which to output the pipeline products. 

### Example 
A small [sample data](https://data.broadinstitute.org/Trinity/CTAT/mutation/ctat_mutation_demo.tar.gz) set is available for testing purposes. The pipeline can be ran on the sample data set by running the following command:

``` 
   python /path/to/ctat_mutations \
   --left reads_1.fq \
   --right reads_2.fq \
   --out_dir varcalling.outdir \
``` 

### Output

The output from the CTAT-Mutations pipeline includes summary tab-delimited reports and interactive visualizations. These are summarized below:

**cancer.tab** - This is primary output file of this pipeline which contains the prioritized set of cancer variants detected in the sample.  Documentation is provided for all [output files and formats](output-files-and-formats).

The CTAT-Mutation outputs many intermediate files as it moves along the pipeline, the final output files include **cancer.vcf** and **cancer.tab**. Cancer.vcf is a specially formatted file (VCF version 4.0) for recording genetic variations containing the meta-information followed by many lines of data indicating variants, their locations, and additional annotation information. Cancer.tab is a tab-delimited file that contains the variant information in a user-friendly format. 


## CTAT-Mutations Variant detection accuracy

We've assessed performance of the CTAT-Mutations pipeline using a variety of methods, including the [Genome in a Bottle] reference data and by applying our pipeline to cancer data sets having matched rna-seq and exome data.

To examine our performance assessment, please visit our [Performance Assessment](Performance-Assessment Report).


## User support
Contact us on our google group https://groups.google.com/forum/#!forum/trinity_ctat_users