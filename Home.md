# Overview
CTAT-mutations is an variant calling pipeline focussed on detecting mutations from expressed RNA sequencing data. It integrates GATK Best Practices along with various filtering databases such as RADAR, dbSNP, 
Mutation detection in RNA-Seq highlights the GATK Best Practices in RNA-Seq variant calling, several sources of variant annotation, and filtering based on CRAVAT.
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

## User support
Contact us on our google group https://groups.google.com/forum/#!forum/trinity_ctat_users