## Installation:

CTAT Mutations installation involves a combination of software and data resources leveraged by the pipeline. Each are described below.

### Software Installation

Recommended - **Docker or Singularity**:  If you use Docker or Singularity, [we provide images](ctat_mutations_docker_singularity) that come with everything you need!

Otherwise, you can [download and install the software and various dependencies](ctat_mutations_software_installation).





## CTAT-mutations Genome Lib Installation

### Step 1: Genome lib setup

The CTAT-mutation lib integrates with the standard CTAT genome lib that's leveraged as part of the [Trinity CTAT project](https://github.com/NCIP/Trinity_CTAT/wiki).   Instructions below describe how to set up your CTAT genome lib and integrate the mutation lib.  It's pretty easy.

Trinity CTAT supports both human genome builds hg19 and hg38, so you can choose whichever version you prefer to operate from, or separately install both so you have flexibility to use either.

#### Hg19 setup

1. Download [GRCh37_v19_CTAT_lib_Feb092018](https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/GRCh37_v19_CTAT_lib_Feb092018.plug-n-play.tar.gz)

>Note, if you already have a CTAT genome lib installed for use with other Trinity CTAT project utilities, feel free to use the genome lib you already have.

2. Download [ctat mutation resource for hg19](https://data.broadinstitute.org/Trinity/CTAT/mutation/mutation_lib.hg19.tar.gz)

3. Uncompress GRCh37_v19_CTAT_lib_Feb092018.plug-n-play.tar.gz

    tar -xvf GRCh37_v19_CTAT_lib_Feb092018.plug-n-play.tar.gz

4. Move mutation_lib.hg19.tar.gz into GRCh37_v19_CTAT_lib_Feb092018/

OR

#### Hg38 setup

1. Download [GRCh38_v27_CTAT_lib_Feb092018](https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/GRCh38_v27_CTAT_lib_Feb092018.plug-n-play.tar.gz)

>Note, if you already have a CTAT genome lib installed for use with other Trinity CTAT project utilities, feel free to use the genome lib you already have.

2. Download [ctat mutation resource for hg38](https://data.broadinstitute.org/Trinity/CTAT/mutation/mutation_lib.hg38.tar.gz) 

3. Uncompress GRCh38_v27_CTAT_lib_Feb092018.plug-n-play.tar.gz
    
    tar -xvf GRCh38_v27_CTAT_lib_Feb092018.plug-n-play.tar.gz

4. Move mutation_lib.hg38.tar.gz into GRCh38_v27_CTAT_lib_Feb092018/

### Step 2: Download Cosmic Resources

Due to licensing requirements, we cannot simply provide Cosmic data resources as part of our mutation lib. You'll need to obtain them separately, but it's fairly straightforward to do, and is free for academics.

Next download [COSMIC resources](https://cancer.sanger.ac.uk/cosmic/download) required in this directory. Depending on the version of genome you need you can install either [COSMIC's hg38](https://cancer.sanger.ac.uk/cosmic/download?genome=38) or [COSMIC's hg19](https://cancer.sanger.ac.uk/cosmic/download?genome=37). You will need to download 2 sets of files: COSMIC Mutation Data (CosmicMutantExport.tsv.gz) and COSMIC Coding Mutation VCF File (CosmicCodingMuts.vcf.gz). Please note, for download to succeed you will need to [register and login](https://cancer.sanger.ac.uk/cosmic/login) to their service. 

### Step 3: Mutation lib integration

Once you have downloaded CosmicMutantExport.tsv.gz AND CosmicCodingMuts.vcf.gz (hg38 or hg19), proceed with mutation lib integration step which will integrate the mutation resource with CTAT_GENOME_LIB (This corresponds to "GRCh37_v19_CTAT_lib_Feb092018" or "GRCh38_v27_CTAT_lib_Feb092018" downloaded in Step 1). You will find this script in ctat-mutations repo in 'mutation_lib_prep' directory.

    #Keep Picard in PICARD_HOME environmental variable like so
    export PICARD_HOME=/path/to/picard

    #Integrate CTAT mutations lib with CTAT genome library (works with Python-2.7)
    python ctat-mutations/mutation_lib_prep/ctat-mutation-lib-integration.py 
         --CosmicCodingMuts CosmicCodingMuts.vcf.gz \
         --CosmicMutantExport CosmicMutantExport.tsv.gz \
         --genome_lib_dir GRCh38_v27_CTAT_lib_Feb092018/ctat_genome_lib_build_dir/ # OR GRCh37_v19_CTAT_lib_Feb092018/
  

Congratulations!  Your CTAT genome lib is now fully configured for use with the ctat-mutations pipeline.


