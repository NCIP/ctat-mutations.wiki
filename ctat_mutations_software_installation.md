> **CTAT-Mutations has been succeeded by [ctat-mutations-DV](https://github.com/MethodsDev/ctat-mutations-DV).** It calls variants with DeepVariant and supports Illumina, PacBio long-read and single-cell RNA-seq. This repository is no longer developed or maintained. New users should start with the [ctat-mutations-DV documentation](https://github.com/MethodsDev/ctat-mutations-DV/wiki).

# CTAT-Mutations installation

Download and install the latest release of CTAT-mutations from the [GitHub CTAT-mutations release page](https://github.com/NCIP/ctat-mutations/releases)

## Software dependencies

CTAT-mutations makes use of the following companion utilities, which should be separately installed if not already available.
1. [Bcftools](http://www.htslib.org/)
1. [Bedtools](https://bedtools.readthedocs.io/)
1. [Cromwell](https://cromwell.readthedocs.io/)
1. [GATK4](https://software.broadinstitute.org/gatk/gatk4) 
1. [igv-reports](https://github.com/igvteam/igv-reports)
1. [pblat](https://icebert.github.io/pblat/)
1. Python packages: requests==2.22.0 open-cravat==2.0.1 pandas==1.2.1 xgboost==1.3.3 statsmodels==0.12.2 ngboost==0.3.9 scikit-learn==0.23.2
1. [Samtools](http://www.htslib.org/)
1. [STAR](https://github.com/alexdobin/STAR/) - note that you'll need the version that's [compatible with the corresponding CTAT genome lib](https://github.com/STAR-Fusion/STAR-Fusion/wiki/STAR-Fusion-release-and-CTAT-Genome-Lib-Compatibility-Matrix) data resources used.

