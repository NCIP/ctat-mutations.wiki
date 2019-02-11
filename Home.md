# Overview
CTAT-mutations is a variant calling pipeline focussed on detecting mutations from expressed RNA sequencing data. It integrates GATK Best Practices along with various filtering databases such as RADAR, dbSNP, RediPortal and COSMIC. We use CRAVAT to filter cancer specific SNPs.

The following flowchart is a simplified visualization of the steps performed in the CTAT-Mutation Pipeline. The RNA labeled steps represent the CTAT-Mutation pipeline workflow for RNA-Seq data. The WXS labeled steps represent the steps performed outside of the CTAT-Mutation pipeline on WXS data. The WXS data is used for performance benchmarking purposes in order to assess the accuracy of the pipeline’s variant calling and filtering on RNA-Seq data, in the absence of true reference SNPs.

<p align="center">
<img src="imgs/flowchart.png" width="600" height="750">
</p>

## Installing CTAT-mutations

The CTAT-mutations pipeline requires the CTAT-mutations software and companion genomic data resources. See our [instructions for installing CTAT-mutations](CTAT-mutations-installation) for details.

### Running the CTAT-mutations pipeline

Once the software and genome lib have been installed, you can use the following command to run the pipeline: 

``` 
   python /path/to/ctat_mutations \
   --left reads_1.fq \
   --right reads_2.fq \
   --out_dir varcalling.outdir \
```

>A small [sample data](https://data.broadinstitute.org/Trinity/CTAT/mutation/ctat_mutation_demo.tar.gz) set is available for testing purposes.  


### Main Output
**cancer.tab** - This is primary output file of this pipeline which contains the prioritized set of cancer variants detected in the sample.  Documentation is provided for all [output files and formats](output-files-and-formats).

### RNAseq Variant Detection
Most genomic variation detection is performed on whole exome and Whole Genome (WGS) and whole exome (WXS) DNA-sequencing data. Alternatively, RNA-Sequencing data would be ideal for variant discovery due to its lower cost and limited biases, along with the ability to interpret gene expression levels, RNA-editing, and alternative splicing detection. Challenges with RNA-Seq lie in its complexity.

## User support
Contact us on our google group https://groups.google.com/forum/#!forum/trinity_ctat_users