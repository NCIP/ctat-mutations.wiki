# Overview
Mutation detection in RNA-Seq highlights the GATK Best Practices in RNA-Seq variant calling, several sources of variant annotation, and filtering based on CRAVAT.

You can run the pipeline 2 ways:
1. [Install and Run pipeline locally](https://github.com/NCIP/ctat-mutations/wiki/Home/_edit#run-pipeline-locally)
2. [Public and Free Galaxy Instance](https://github.com/NCIP/ctat-mutations/wiki/Home/_edit#public-and-free-galaxy-instance)

## Install and Run pipeline locally

### Requirements
The following software is required before running the RNA-Seq variant calling pipeline. Look below for the supported versions. PLEASE use the supported versions of the tools, other versions are not supported and may not work.

### Current versions
At the time of writing this documentation the following versions of software are being used successfully. Other versions of the software dependencies may also be viable but are not supported.

1. [GATK](https://software.broadinstitute.org/gatk/gatk4) 
2. [Java 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
3. [Python 2.7](https://www.python.org/download/releases/2.7/)
4. [PICARD tools 1.118](https://github.com/broadinstitute/picard/tree/1.118)
5. [STAR Aligner 2.5.2b](https://github.com/alexdobin/STAR/tree/2.5.2b) 
6. [Samtools 1.3](http://www.htslib.org/doc/samtools-1.3.html)

### Clone Repo
git clone https://github.com/NCIP/ctat-mutations.git

### Resources and installation:

Two genome versions available hg19 and hg38. Follow 4 steps below depending on version you choose:

1. Download [hg19 CTAT_GENOME_LIB](https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/GRCh37_v19_CTAT_lib_Feb092018.plug-n-play.tar.gz)

2. Download [ctat mutation resource for hg19](https://data.broadinstitute.org/Trinity/CTAT/mutation/mutation_lib.hg19.tar.gz)

3. Uncompress GRCh37_v19_CTAT_lib_Feb092018.plug-n-play.tar.gz

    tar -xvf GRCh37_v19_CTAT_lib_Feb092018.plug-n-play.tar.gz

4. Move mutation_lib.hg19.tar.gz into GRCh37_v19_CTAT_lib_Feb092018/

OR

1. Download the [hg38 CTAT_GENOME_LIB](https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/GRCh38_v27_CTAT_lib_Feb092018.plug-n-play.tar.gz)

2. Download the [ctat mutation resource for hg38](https://data.broadinstitute.org/Trinity/CTAT/mutation/mutation_lib.hg38.tar.gz) 

3. Uncompress GRCh38_v27_CTAT_lib_Feb092018.plug-n-play.tar.gz

    tar -xvf GRCh38_v27_CTAT_lib_Feb092018.plug-n-play.tar.gz

4. Move mutation_lib.hg38.tar.gz into GRCh38_v27_CTAT_lib_Feb092018/

Next download [COSMIC resources](https://cancer.sanger.ac.uk/cosmic/download) required in this directory. Depending on the version of genome you need you can install either [COSMIC's hg38](https://cancer.sanger.ac.uk/cosmic/download?genome=38) or [COSMIC's hg19](https://cancer.sanger.ac.uk/cosmic/download?genome=37). You will need to download 2 sets of files: COSMIC Mutation Data (CosmicMutantExport.tsv.gz) and COSMIC Coding Mutation VCF File (CosmicCodingMuts.vcf.gz). Please note, for download to succeed you will need to [register and login](https://cancer.sanger.ac.uk/cosmic/login) to their service. 

Once you have downloaded CosmicMutantExport.tsv.gz AND CosmicCodingMuts.vcf.gz (hg38 or hg19), proceed with mutation lib instegration step which will integrate the mutation resource with CTAT_GENOME_LIB. You will find this script in ctat-mutations repo in 'src' directory.

    #Keep Picard in PICARD_HOME environmental variable like so
    export PICARD_HOME=/path/to/picard

    #Integrate CTAT mutations lib with CTAT genome library
    python ctat-mutation-lib-integration.py \
    --CosmicMutantExport CosmicMutantExport.tsv.gz \
    --CosmicCodingMuts CosmicCodingMuts.vcf.gz \
    --genome_lib_dir GRCh37_v19_CTAT_lib_Feb092018/ # OR GRCh38_v27_CTAT_lib_Feb092018/

## Public and Free Galaxy Instance
This tool, as well as others, is installed at Indiana University on a publically available Galaxy instance free to use for cancer research. Please register and use this service (https://galaxy.ncgas-trinity.indiana.edu/user/login). 

### Run Pipeline

Download demo data at https://data.broadinstitute.org/Trinity/CTAT/mutation/demo_data.tar.gz

You will need the following files ( found in the resource bundle ):

A reference genome ( fasta )
A vcf file of all know variants for your reference genome ( vcf, for example a dbSNP vcf )
2 paired RNASeq samples ( fasta or fasta.qz)
Either put the ctat_mutations in your path or go to its directory.

Git Clone the repo

    #Git clone
    git clone https://github.com/NCIP/ctat-mutations.git

Use the following command: Note: values in {} will need to be updated with actual files / options.
    
    ctat_mutations \
    --reference {reference_genome.fa} \
    --vcf {reference_genome.vcf} \
    --left {left_sample.fa} \
    --right {right_sample.fa} \
    --threads 8 \
    --cosmic_vcf {cosmic.vcf} \
    --rediportal {rediportal.txt} \
    --radar {radar.txt} \
    --log log.txt \
    --tissue_type {tissue} \
    --email {your@email.com} \
    --cravat_annotation_header { ctat-mutations/headers/cravat_annotation.txt } \
    --is_hg19 \ (Use --is_hg38 for hg38)
    --out_dir rnaseq_mut_out \
    --plot \
    --index {star_index} \
    --bed {reference.bed}

The following arguments are optional and needed to turn on CRAVAT associated functionality:
```
--tissue_type
--email
--cravat_annotation_header
--is_hg19 or --is_hg38
```
The following arguments are optional and needed for RNA editing filtering:
```
--rediportal
--radar
```

The following arguments are needed for some of the functionality involved in annotation and filtering:
```
--cosmic_vcf (Please refer to Resources and Installation section for COSMIC installation)
--vcf
```
## Annotation files
##### DBSNP annotations
The dbsnp annotations in the resource bundle are postprocessed to generate a *.gz file and an index file
```
# gzip the vcf file
bgzip -c dbsnp.vcf > dbsnp.vcf.gz

# Create index
java -jar gatk.jar IndexFeatureFile -F dbsnp.vcf.gz
```
##### REDIportal annotations
For hg19, the dataset for REDIportal annotation was downloaded from http://srv00.recas.ba.infn.it/atlas/download.html  
For hg38 conversion, we used [LiftOver](http://genome.ucsc.edu/cgi-bin/hgLiftOver)
```
Convert the hg19 dataset to bed format:
awk '{print $1 "\t" ($2 - 1) "\t" $2}' rediportal.txt > rediportal_hg37.bed
Use LiftOver
```
##### RADAR annotations
The RADAR annotations were downloaded for [Hg19](http://lilab.stanford.edu/GokulR/database/Human_AG_all_hg19_v2.txt)
and [Hg38](https://s3.amazonaws.com/biodata/annotation/RADAR/hg38/RADAR.bed.gz)

## User support
Contact us on our google group https://groups.google.com/forum/#!forum/trinity_ctat_users