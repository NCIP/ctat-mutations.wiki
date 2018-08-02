# Overview
Mutation detection in RNA-Seq highlights the GATK Best Practices in RNA-Seq variant calling, several sources of variant annotation, and filtering based on CRAVAT.

# Public and Free Galaxy Instance
This tool, as well as others, is installed at Indiana University on a publically available Galaxy instance free to use for cancer research. Please register and use this service (https://galaxy.ncgas-trinity.indiana.edu/user/login). To run the tool locally continue reading.

# Quick Start
Download and install the resource files following instructions.

Download demo data at https://data.broadinstitute.org/Trinity/CTAT/mutation/demo_data.tar.gz

You will need the following files ( found in the resource bundle ):

A reference genome ( fasta )
A vcf file of all know variants for your reference genome ( vcf, for example a dbSNP vcf )
2 paired RNASeq samples ( fasta or fasta.qz)
Either put the ctat_mutations in your path or go to its directory.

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
    --cravat_annotation_header { Trinity_CTAT/mutation/headers/cravat_annotation.txt } \
    --is_hg19 \
    --out_dir rnaseq_mut_out \
    --plot \
    --index {star_index} \
    --bed {reference.bed}

# Requirements
The following software is required before running the RNA-Seq variant calling pipeline. Please look below for the supported versions. PLEASE use the supported versions of the tools, other versions are not supported and may not work.

## Current versions
At the time of writing this documentation the following versions of software are being used successfully. Other versions of the software dependencies may also be viable but are not supported.

1. [GATK](https://software.broadinstitute.org/gatk/gatk4) 
2. [Java 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
3. [Python 2.7](https://www.python.org/download/releases/2.7/)
4. [PICARD tools 1.118](https://github.com/broadinstitute/picard/tree/1.118)
5. [STAR Aligner 2.5.2b](https://github.com/alexdobin/STAR/tree/2.5.2b) 

Make sure to append to your PATH the path to STAR aligner, Picard-Tools and GATK jars.

## Resources and installation:

Two genome versions available hg19 and hg38.

Download the ctat mutation resource files for [hg19](https://data.broadinstitute.org/Trinity/CTAT/mutation/mutation_resources_hg19.tar.gz)

Download the ctat mutation resource files for [hg38](https://data.broadinstitute.org/Trinity/CTAT/mutation/mutation_resources_hg38.tar.gz)

Once downloaded follow steps below:

`#Unzip the resource`
`tar -xvf mutation_resources_hg19.tar.gz or tar -xvf mutation_resources_hg38.tar.gz`

`#Change directory`
`cd mutation_resources_hg19 or mutation_resources_hg38`

Next download and install [COSMIC resources](https://cancer.sanger.ac.uk/cosmic/download) required in this directory. Depending of the version of genome you need you can install either [hg38](https://cancer.sanger.ac.uk/cosmic/download?genome=38) or [hg19](https://cancer.sanger.ac.uk/cosmic/download?genome=37). You will need to download 2 sets of files: COSMIC Mutation Data (CosmicMutantExport.tsv.gz) and coding VCF File (CosmicCodingMuts.vcf.gz). Please note, for download to succeed you will need to [register and login](https://cancer.sanger.ac.uk/cosmic/login) to their service. 

Once you have downloaded CosmicMutantExport.tsv.gz AND CosmicCodingMuts.vcf.gz (hg38 or hg19), proceed to integrate these two files.

`#Integrate 2 COSMIC files downloaded`
`python integrate_cosmic_resouces.py \`
       `--mutant_tsv CosmicMutantExport.tsv \`
       `--coding_vcf CosmicCodingMuts.vc.gz \`
       `--outfile CosmicCodingMuts_v72_grch37_updated_chr.vcf **OR** CosmicCodingMuts_v72_grch38_updated_chr.vcf`

# Pipeline behavior
Note that if an error occurs on a command, the pipeline should not produce files that would have resulted from that command, so no partial files should be created in the pipeline. As well, if the pipeline was stopped midway for some reason, when ran again with the same settings, the pipeline will pick-up where it left off.

There is an option to run the pipeline with a clean command line argument. This is not a default behavior. If used, when an intermediary file is made in the pipeline that is not an input file and not a final result, it is only kept until it is no longer needed for commands and then it is deleted. This keeps the footprint of the run down.

If any of these behaviors are not true, please let me know ttickle@broadinstitute.org

Gzipped files
The pipeline recognizes the .gz extension and any commands using this will automatically have the .gz file unzipped and piped in for use making any command compatible with zipped files. Please use them space footprints.

Updating paths
Several jars are used in this pipeline. If you need, you may supply the path of any command. This occurs with the -u/update command .

Argument Help
More specific help with command line arguments can be found with the following commands:

python rnaseq_mutation_pipeline.py --help