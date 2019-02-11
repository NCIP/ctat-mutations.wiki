### Reference SNPs are known
Identifying variant calling using four methods - Reference is known
For performance benchmarking of different variant calling pipelines, we utilized high confidence variant calls for one patient - NA12878 published by the Genome in a Bottle (GIAB) consortium. We compared the performance of 4 pipelines -


1. Standard →  BWA aligner + GATK-4.0 variant caller
2. Standard-STAR →  STAR aligner + GATK-4.0 variant caller
3. Mutpip →  CTAT-mutations pipeline (based on GATK-4.0) - not filtered for RNA edits
4. Mutpip-RNA edit → CTAT-mutations pipeline with filtered RNA edits  


Finally, we excluded SNPs outside the Genome in a Bottle high confidence call regions and compared to the true positives reported by the Genome in a Bottle Consortium. We also performed a genome-based approach to variant calling for comparison.

<img src="imgs/Examples/GIAB_RNAseq/PR.png" width="350" height="300">
<img src="imgs/Examples/GIAB_RNAseq/ROC.png" width="350" height="300">
<p align="center">
<img src="imgs/Examples/GIAB_RNAseq/plot_snp_freq.png" width="500" height="400">
</p>
From the benchmarking results, we observe that the mutation pipeline with RNA edits has the highest accuracy compared to other pipelines. The accuracy statistics are given in the following table: 

|Pipeline|tp|fp|fn|sn|ppv|
|-------|--|--|--|--|---|
|Std|35839|51485|2856|0.926192014472154|0.4104140900554258|
|Std_stat|34912|18383|2000|0.9458170784568704|0.6550708321606155|
|Mutpip|34763|12639|2233|0.9396421234728078|0.7333656807729632|
|Mutpip-rnaedit|33819|7|3178|0.9141011433359462|0.9997930585939809|

In the SNP frequency histogram, we also notice that Mutpip-RNAedit has the lowest number of A--> G and T-->C 
 RNA edit conversions.

### Exome-RNAseq data
If the reference SNPs are not available, we provide a way to use exome reads as a reference.

#### Precision-Recall curve
<img src="imgs/Examples/GIAB_Exome_RNA/rna_PR.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/rnaedit_PR.png" width="350" height="300">

#### ROC curve
<img src="imgs/Examples/GIAB_Exome_RNA/rna_roc.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/rnaedit_roc.png" width="350" height="300">

#### SNP frequency
<img src="imgs/Examples/GIAB_Exome_RNA/plot_snp_freq.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/plot_snp_freq_rnaedit.png" width="350" height="300">

|Pipeline|tp|fp|fn|sn|ppv|
|-------|--|--|--|--|---|
|Std|35839|51485|2856|0.926192014472154|0.4104140900554258|
|Std_stat|34912|18383|2000|0.9458170784568704|0.6550708321606155|
|Mutpip|34763|12639|2233|0.9396421234728078|0.7333656807729632|
|Mutpip-rnaedit|33819|7|3178|0.9141011433359462|0.9997930585939809|

In the absence of reference SNPs information, we compare the SNPs from the exome data to RNAseq data. 