# Overview
Mutation detection in RNA-Seq highlights the GATK Best Practices in RNA-Seq variant calling, several sources of variant annotation, and filtering based on CRAVAT.

You can run the pipeline 2 ways:
1. [Install and Run pipeline locally](https://github.com/NCIP/ctat-mutations/wiki#run-pipeline-locally)
2. [Public and Free Galaxy Instance](https://github.com/NCIP/ctat-mutations/wiki#public-and-free-galaxy-instance)
3. [Conda Installation](https://github.com/NCIP/ctat-mutations/wiki#conda-installation)

## Install and Run pipeline locally

### Requirements
The following software is required before running the RNA-Seq variant calling pipeline. Look below for the supported versions. PLEASE use the supported versions of the tools, other versions are not supported and may not work.

### Current versions
At the time of writing this documentation the following versions of software are being used successfully. Other versions of the software dependencies may also be viable but are not supported.

1. [GATK4](https://software.broadinstitute.org/gatk/gatk4) 
2. [Java 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
3. [Python 2.7 or 3.x](https://www.python.org/)
4. [PICARD tools](https://broadinstitute.github.io/picard/)
5. [STAR Aligner](https://github.com/alexdobin/STAR/) 
6. [Samtools](http://www.htslib.org/)
7. [Bcftools](http://www.htslib.org/)
8. [Tabix] (http://www.htslib.org/doc/tabix.html)

### Clone Repo
git clone https://github.com/NCIP/ctat-mutations.git

### Resources and installation:

Refer to [README](https://github.com/NCIP/ctat-mutations/tree/no_sciedpiper/mutation_lib_prep) on prepping the mutation genome resources.

### Run Pipeline (Usage)

**Please [install](https://github.com/NCIP/ctat-mutations/wiki#install-and-run-pipeline-locally) required dependencies and [set up genome resource](https://github.com/NCIP/ctat-mutations/wiki#resources-and-installation) directory before running the pipeline.**

1. Download and uncompress demo data at https://data.broadinstitute.org/Trinity/CTAT/mutation/ctat_mutation_demo.tar.gz 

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
   --out_dir varcalling.outdir \
   --threads 8 \
   --variant_filtering_mode GATK \
   --left demo_data/FLI1.left.fq \
   --right demo_data/FLI1.right.fq \
   --variant_call_mode GATK \
   --tissue_type Other \
   --email yourname@broadinstitute.org
```
### Main Output
**cancer.tab** - This is main output file of this pipeline which has all the cancer variants detected in the sample. Following are the column headers and its description:

CHROM - chromosome  
POS - The 1-based position of the variation on the given sequence.  
REF - Base(s) at position in the reference genome (hg38)  
ALT - Alternate base(s)  
GENE -  Gene name 
DP - combined depth across samples    
QUAL - A quality score associated with the inference of the given alleles.    
MQ - RMS mapping quality    
SAO - An integer that indicates variant allele origin.  The accepted values for this tag are: 0 - unspecified, 1 - Germline, 2 - Somatic, 3 - Both.  Note: "SAO" is "SNP Allele Origin".  We have changed "SNP" to the more inclusive term "variant"; the tag "SAO" remains in the vcf files.   
NSF - The consequence of the variation is a non-synonymous frameshift -- a coding region variation where one allele in the set changes all downstream amino acids.    
NSM - The consequence of the variation is a non-synonymous (missense) change -- it is a coding region variation where one allele in the set changes the amino acid, but translation continues.     
NSN - The consequence of the variation is a non-synonymous stop codon (nonsense) -- it is a coding region variation where one allele in the set changes to a STOP codon (TER or *).   
TUMOR - Tumor type  
TISSUE - tissue name      
COSMIC_ID - COSMIC database ID  
KGPROD - Indicates the variation was submitted as part of the 1000 Genomes Project      
RS -  The consequence of the variation is a non-synonymous frameshift -- a coding region variation where one allele in the set changes all downstream amino acids.      
PMC - Indicates that links exist from the variant's rs record to a PubMed Central article.      
CHASM_PVALUE - Empirical p-value (probability that passenger variant is misclassified as a driver).      
CHASM_FDR - False discovery rate expected (Benjamini-Hochberg multiple testing correction).     
VEST_PVALUE - Empirical p-value (probability that benign variant is misclassified as pathogenic).   
VEST_FDR - Composite false discovery rate (Benjamini-Hochberg multiple testing correction) for non-silent variants in the gene combined with Stoufferâ€™s Z-score method. 

### Description of all outputs
**annotated_min_filtered.vcf.gz**- bcftools annotates file obtained from CRAVAT generated output   
**refGene.sort.bed**- reference sorted BED file   				    
**variants_initial_filtering_clean_snp_RNAedit.vcf.gz.csi**- indexed filtered RNAedit filter applied file  
**cancer.tab**- CRAVAT generated VCF file converted to tab delimited format  	       
**variants.vcf**- GATK’s Haplotype caller generates this file which is in VCF format with raw, unfiltered SNP and indel calls.  				    
**variants_initial_filtering_clean_snp_RNAedit.vcf_dbsnp.vcf.gz**- annotated dbsnp variants filtered file  
**cancer.vcf**- groomed VCF file  		       
**variants.vcf.idx**- indexed variants.vcf file  
**variants_initial_filtering_clean_snp_RNAedit.vcf_snpeff.vcf** - filtered VCF file snpeff annotated   
**variants_initial_filtering.vcf**- initially filtered variants file by VariantFiltration in GATK4.   
**variants_initial_filtering.vcf.idx**- indexed filtered vcf file  		    **variants_initial_filtering_clean_snp_RNAedit.vcf_snpeff_updated.vcf.gz** - snpeff annotated variants filtered file  
**mutation_inspector.json** - JSON file including all mutations, required for visualization       
**variants_initial_filtering_clean_snp_RNAedit.vcf.gz**  - RNAedit variant filters REDIportal and RADAR applied.  
**variants_initial_filtering_clean_snp_RNAedit.vcf_snpeff_updated.vcf.gz.csi** - indexed snpeff annotated variants filtered file  

## Public and Free Galaxy Instance
This tool, as well as others in Trinity CTAT realm, is installed at Indiana University on a publicly available Galaxy instance free to use for cancer research. Please register and use this service (https://galaxy.ncgas-trinity.indiana.edu/user/login).

## Conda Installation
```
   conda install ctat-mutations=2.0.0 
```
Please note, you still need to [set up the resource library](https://github.com/NCIP/ctat-mutations/tree/no_sciedpiper/mutation_lib_prep) correctly. 

Invoke the pipeline like so:
```
ctat_mutations \
--plot \
--out_dir </path/out_dir> \
--threads 8 \ 
--variant_filtering_mode GATK \
--left ctat_mutation_demo_1.fastq \
--right ctat_mutation_demo_2.fastq \
--variant_call_mode GATK \
--tissue_type Other \
--email <cravat_registered_username@youremail.com>
```

## User support
Contact us on our google group https://groups.google.com/forum/#!forum/trinity_ctat_users