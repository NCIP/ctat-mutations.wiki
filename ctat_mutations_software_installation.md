# CTAT-Mutations installation

Download and install the latest release of CTAT-mutations from the [GitHub CTAT-mutations release page](https://github.com/NCIP/ctat-mutations/releases)

## Software dependencies

CTAT-mutations makes use of the following companion utilities, which should be separately installed if not already available.

1. [GATK4](https://software.broadinstitute.org/gatk/gatk4) 
2. [PICARD tools](https://broadinstitute.github.io/picard/)
3. [STAR Aligner](https://github.com/alexdobin/STAR/)  note, you'll need the version that's [compatible with the corresponding CTAT genome lib](https://github.com/STAR-Fusion/STAR-Fusion/wiki/STAR-Fusion-release-and-CTAT-Genome-Lib-Compatibility-Matrix) data resources to be used.
4. [Samtools](http://www.htslib.org/)
5. [Bcftools](http://www.htslib.org/)
6. [Tabix](http://www.htslib.org/doc/tabix.html)


## Required Environmental Variables

The CTAT-mutations pipeline depends on the following environmental variables being set:

```
   export GATK_HOME=/path/to/GATK_basedir
   export PICARD_HOME=/path/to/picard_basedir
   export CTAT_GENOME_LIB=/path/to/installed/ctat_genome_lib
```

>Note, for routine use, you should set these values permanently in your ~/.bashrc file or have other means to ensure that they are set prior to each invocation of the CTAT-Mutations Pipeline.