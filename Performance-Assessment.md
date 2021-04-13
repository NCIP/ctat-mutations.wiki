
# Performance Benchmarking

# Intro

<p align="justify">
The following is a variant identification analysis performed on CTAT-Mutation pipeline outputs in order to assess the pipeline's accuracy and performance. To validate the accuracy CTAT-Mutation pipeline was applied to GM12878 cell line, referred to as the Genome In A Bottle (GIAB), then benchmarked against the well-curated high confidence reference variants provided by the GIAB consortium. Performance is measured with Precision-Recall (PR) and Receiver-Operating (ROC) curves plotted under several different coverage thresholds. 
</p>

# Outline
- [Intro](#Intro)
- [Dataset](#Dataset)
- [Analysis](#Analysis)


# Dataset

<p align="justify">
For the following analysis, GM12878 **Genome in the Bottle** (GIAB) cell line was chosen. 
The RNA is sequenced to a depth of 80 million. The reads are 150-bp paired-end reads sequenced using Illumina NextSeq (SRA accession - SRS2267720). GIAB is a public-private-academia consortium hosted by the National Institute of Standards and Technology (NIST) to develop reference methods, reference data and reference standards for research purposes.
</p>

The dataset has the following advantages :
1. The transcriptome, exome, and whole genome have been deeply sequenced for these samples, allowing accurate identification of variants from RNA and DNA of the same individual.

2. Matching between RNA and DNA samples enables certainty in RNA SNP calls. 
The RNA variant calls are compared with the variants present in the more reliable DNA samples, ensuring confidence in the RNA-seq variant calls. The GM12878 cell line has been extensively studied, and SNPs detected in its genome have been continuously deposited into dbSNP. These features make GM12878 good candidate set for evaluating the precision and sensitivity of the CTAT-mutations pipeline.


RNAseq reads:
```
https://www.ncbi.nlm.nih.gov/sra/?term=SRR5665260 
```
High Confidence Regions:
```
https://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/release/NA12878_HG001/latest/GRCh37/HG001_GRCh37_GIAB_highconf_CG-IllFB-IllGATKHC-Ion-10X-SOLID_CHROM1-X_v.3.3.2_highconf_nosomaticdel.bed
```
Reference SNPs: 
```
https://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/release/NA12878_HG001/latest/GRCh37/HG001_GRCh37_GIAB_highconf_CG-IllFB-IllGATKHC-Ion-10X-SOLID_CHROM1-X_v.3.3.2_highconf_PGandRTGphasetransfer.vcf.gz
```
Exome bam file (when Exome is used as a reference):
```
ftp://ftp-trace.ncbi.nih.gov/giab/ftp/data/NA12878/Garvan_NA12878_HG001_HiSeq_Exome/project.NIST_NIST7035_H7AP8ADXX_TAAGGCGA_1_NA12878.bwa.markDuplicates.bam
```

# Analysis

<p align="justify">
CTAT-Mutations frames SNV refinement as a class-imbalance classification problem, and INDEL refinement as a regression-based classification problem, simultaneously targeting both somatic and germline variants. The models leveraged in the CTAT-Mutation pipeline go through hyperparameter optimization with standard 10-fold cross-validation designed to optimize their F1 scores. The F1 score can be thought of as a weighted average of the precision and recall. Therefore the F1 score is chosen to optimize as it achieves the best trade-off between sensitivity and specificity. There are Five tree based models (ADABOOST, GB, NGB, SGB, RF), and three linear based models (SVML, SVM, LR). 
<br /> <br />
For benchmarking purposes, reference variants provided by the GIAB consortium and Exome sequencing variants are used as known/true variance references. 
</p>


### Performance measures: 

```
TP (True Positive): SNP detected by CTAT-mutations pipeline same as the reference
FP (False Positive): SNP detected by CTAT-mutations pipeline but not found in the reference
FN (False Negative): SNP undetected by CTAT-mutations pipeline but found in the reference
TN (True Negative): 3.2e9-(TP + FP + FN) 
False Positive Rate = fp/(fp+tn)
Sensitivity = float(tp)/(tp + fn)
Positive Predictive Value = float(tp)/(tp + fp)
False Discovery Rate = 1 - PPV
F1 = (2 * SN * PPV) / (SN + PPV)
```

### Symbol to Algorithm reference:
| Symbol   | Algorithm                                                  |
|----------|------------------------------------------------------------|
| ADABOOST | Adaboosting                                                |
| GB       | Gradient Boosting                                          |
| SGB      | Stochastic Gradient Boosting                               |
| NGB      | Natural Gradient boosting                                  |
| RF       | Random Forest                                              |
| SVML     | Support Vector Machine with a Linear kernel                |
| SVM-RBF  | Support Vector Machine with a Radial Basis Function kernel |
| LR       | Logistic Regression                                        |


The following plots are F1 scores for CTAT-Mutation pipeline outputs leveraging the assigned algorithm, along with a baseline output. 

### GIAB Reference Variants 

<img src="imgs/Examples/GIAB_RNAseq/SNP_Ref.png" width="350" height="300" alt='PR curve'>
<img src="imgs/Examples/GIAB_RNAseq/.png" width="350" height="300" title='ROC curve'>


The Precision-Recall(PR) curves and Receiver Operating(ROC) curves are plotted at a minimum coverage threshold of 1, 3, 5, 10 and 20. Each of the minimum coverage is filtered at read depth of 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 20, 30, 40, 50 and 60 to obtain the final plots. We also compare the SNP frequencies of 'A:G', 'T:C', 'G:C', 'C:A', 'G:A', 'C:T', 'T:G', 'C:G', 'G:T', 'A:T', 'A:C' and 'T:A' conversions to access the accuracy of different pipelines.
 
#### Reference SNPs are known
In this analysis, we ran four different pipelines for the performance benchmarking of the variant calling process.

1. Standard →  BWA aligner + GATK-4.0 variant caller
2. Standard-STAR →  STAR aligner + GATK-4.0 variant caller
3. Mutpip →  CTAT-mutations pipeline (based on GATK-4.0) - not filtered for RNA edits
4. Mutpip-RNA edit → CTAT-mutations pipeline with filtered RNA edits 

After running each pipeline, we excluded the SNPs that did not lie in the high confidence regions specified by GIA consortium. We utilized the Reference SNPs from GIAB consortium as a reference to the variant calls of the above-mentioned pipelines.

Here, we have shown the performance comparison of the four pipelines at a read depth of 10. We observe that STAR aligner (Standard-STAR) provides better accuracy than BWA aligner (Standard pipeline). Additionally, the accuracy of CTAT-mutations increases with the filtering through RNA-editing databases.

<img src="imgs/Examples/GIAB_RNAseq/ROC.png" width="350" height="300" alt='PR curve'>
<img src="imgs/Examples/GIAB_RNAseq/PR.png" width="350" height="300" title='ROC curve'>

The summary statistics are given in the following table: 

|Pipeline|tp|fp|fn|sn|ppv|
|-------|--|--|--|--|---|
|Std|35839|51485|2856|0.9261|0.4104|
|Std_stat|34912|18383|2000|0.9458|0.6550|
|Mutpip|34763|12639|2233|0.9396|0.7333|
|Mutpip-rnaedit|33819|7|3178|0.9141|0.9997|

Similarly, in the SNP frequency histogram, we notice that the Mutpip-RNAedit has the lowest number of A--> G and T-->C 
 RNA edit conversions.
<p align="center">
<img src="imgs/Examples/GIAB_RNAseq/plot_snp_freq.png" width="500" height="400">
</p>

#### Exome as Reference
In this section, we accessed the accuracy of our pipeline for the case where true reference SNPs are not available by alternatively using Exome Reads (or bam) as a reference. We run the Exome alignment through GATK pipeline and only include the SNPs called in the exonic region for our benchmarking analysis. The plots are generated in the similar manner as shown previously in the above section.

The flowchart below represents the exome and rna-seq mutation detection workflows.  The RNA labeled steps represent the CTAT-Mutation pipeline workflow for RNA-Seq data. The WXS labeled steps represent the steps performed outside of the CTAT-Mutation pipeline on WXS data. The WXS data is used for performance benchmarking purposes in order to assess the accuracy of the pipeline’s variant calling and filtering on RNA-Seq data, in the absence of true reference SNPs.

<p align="center">
<img src="imgs/flowchart.png" width="600" height="750">
</p>



### Precision-Recall curve
<img src="imgs/Examples/GIAB_Exome_RNA/rna_PR.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/rnaedit_PR.png" width="350" height="300">

### ROC curve
<img src="imgs/Examples/GIAB_Exome_RNA/rna_roc.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/rnaedit_roc.png" width="350" height="300">

The summary statistics for plot construction is given in the following table : 

|Pipeline|tp|fp|fn|sn|ppv|
|-------|--|--|--|--|---|
|Mutpip|17036|2316|1466|0.9207|0.8803|
|Mutpip-rnaedit|16708|1252|1796|0.9029|0.9302|

### SNP frequency
<img src="imgs/Examples/GIAB_Exome_RNA/plot_snp_freq.png" width="350" height="300">
<img src="imgs/Examples/GIAB_Exome_RNA/plot_snp_freq_rnaedit.png" width="350" height="300">

Similar to the previous section, we notice that CTAT-mutpip does a better job at filtering RNA-editing SNPs and provides better accuracy.

