# Overview
Mutation detection in RNA-Seq highlights the GATK Best Practices in RNA-Seq variant calling, several sources of variant annotation, and filtering based on CRAVAT.

You can run the pipeline 2 ways:
1. [Install and Run pipeline locally](https://github.com/NCIP/ctat-mutations/wiki#run-pipeline-locally)
2. [Public and Free Galaxy Instance](https://github.com/NCIP/ctat-mutations/wiki#public-and-free-galaxy-instance)

## Install and Run pipeline locally

### Requirements
The following software is required before running the RNA-Seq variant calling pipeline. Look below for the supported versions. PLEASE use the supported versions of the tools, other versions are not supported and may not work.

### Current versions
At the time of writing this documentation the following versions of software are being used successfully. Other versions of the software dependencies may also be viable but are not supported.

1. [GATK4](https://software.broadinstitute.org/gatk/gatk4) 
2. [Java 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
3. [Python 2.7](https://www.python.org/download/releases/2.7/)
4. [PICARD tools 1.118](https://github.com/broadinstitute/picard/tree/1.118)
5. [STAR Aligner 2.5.2b](https://github.com/alexdobin/STAR/tree/2.5.2b) 
6. [Samtools 1.3](http://www.htslib.org/doc/samtools-1.3.html)
7. [bcftools](https://samtools.github.io/bcftools/)

### Clone Repo
git clone https://github.com/NCIP/ctat-mutations.git

### Resources and installation:

Refer to [README](https://github.com/NCIP/ctat-mutations/tree/no_sciedpiper/mutation_lib_prep) on prepping the mutation genome resources.

### Run Pipeline (Usage)

**Please [install](https://github.com/NCIP/ctat-mutations/wiki#install-and-run-pipeline-locally) and [set up genome resource](https://github.com/NCIP/ctat-mutations/wiki#resources-and-installation) directory before running the pipeline.**

1. Download and uncompress demo data at https://data.broadinstitute.org/Trinity/CTAT/mutation/demo_data.tar.gz. 

2. Set up environment
   ```
   export GATK_HOME=/path/to/GATK
   export PICARD_HOME=/path/to/picard
   export CTAT_GENOME_LIB=/path/to/installed/ctat_genome_lib
   ```

3. Use the following command to run the pipeline: 
   Note: values in {} will need to be updated with actual files / options.
   ``` 
   python ctat-mutations/ctat_mutations \
   --plot \
   --out_dir {OUT_DIR} \
   --threads 8 \ 
   --log {OUT_DIR}/variant_calling.log \
   --variant_filtering_mode GATK \
   --left {demo_data}/FLI1.left.fq \
   --right {demo_data}/FLI1.right.fq \
   --variant_call_mode GATK \
   --tissue_type Other \
   --email bankapur@broadinstitute.org

   #The following arguments are optional and needed to turn on CRAVAT associated functionality:

   --tissue_type
   --email
   --cravat_annotation_header
   --is_hg19 or --is_hg38

   #The following arguments are optional and needed for RNA editing filtering:

   --rediportal
   --radar


   #The following arguments are needed for some of the functionality involved in annotation and filtering:

   --cosmic_vcf (Please refer to Resources and Installation section for COSMIC installation)
   ```


## Public and Free Galaxy Instance
This tool, as well as others, is installed at Indiana University on a publically available Galaxy instance free to use for cancer research. Please register and use this service (https://galaxy.ncgas-trinity.indiana.edu/user/login). 

## User support
Contact us on our google group https://groups.google.com/forum/#!forum/trinity_ctat_users