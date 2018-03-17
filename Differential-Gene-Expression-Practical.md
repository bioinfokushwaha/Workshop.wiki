### The following steps are involved:
* Data download
* Quality assessment and control (optional:not need for exercise)
* de novo RNASeq assembly through Trinity (optional:not need for exercise)
* Evaluating the quality of the assembly  (optional: not need for exercise)
* Quantifying transcript expression levels
* Identifying differentially expressed (DE) transcripts


### About the Tutorial
This tutorial is based on Trinity toolkit script and programs along with other software and tools. For the exercise, 
a small part of original dataset have been used. So, participants have the opportunity to complete an assembly without using whole dataset. But, already QC and de novo assembly have been performed for exercise to save time. 


### Availability of data
Pair end Illumina data for exercise can be download from here:
[Download](http://genomedata.org/rnaseq-tutorial/practical.tar)
(CB:rnaseq-tutorial)

## 1. RNAseq data download
Download the input data to your tutorial working directory by using following unix commands

```
$ mkdir $HOME/RNAseq && cd $HOME/RNASeq && mkdir Data && cd Data
$ wget http://genomedata.org/rnaseq-tutorial/practical.tar
```

Unpack the downloaded data. You will have 6 sets (12 files) of paired end fastq files in fastq format.

```
$ tar -xvf practical.tar
$ ls
```

May be, it is better to change file name for convenience
```
    mv hcc1395_normal_rep1_r1.fastq.gz NR1_r1.fastq.gz
    mv hcc1395_normal_rep1_r2.fastq.gz NR1_r2.fastq.gz
    mv hcc1395_normal_rep2_r1.fastq.gz NR2_r1.fastq.gz
    mv hcc1395_normal_rep2_r2.fastq.gz NR2_r2.fastq.gz
    mv hcc1395_normal_rep3_r1.fastq.gz NR3_r1.fastq.gz
    mv hcc1395_normal_rep3_r2.fastq.gz NR3_r2.fastq.gz
    mv hcc1395_tumor_rep1_r1.fastq.gz TR1_r1.fastq.gz
    mv hcc1395_tumor_rep1_r2.fastq.gz TR1_r2.fastq.gz
    mv hcc1395_tumor_rep2_r1.fastq.gz TR2_r1.fastq.gz
    mv hcc1395_tumor_rep2_r2.fastq.gz TR2_r2.fastq.gz
    mv hcc1395_tumor_rep3_r1.fastq.gz TR3_r1.fastq.gz
    mv hcc1395_tumor_rep3_r2.fastq.gz TR3_r2.fastq.gz
```
It can be difficult when you have large number of files for processing.

    #!/bin/bash
    for f in *.fastq.gz
    do  file=`echo ${f}|sed 's/hcc1395_//;s/normal_/N/;s/rep/R/;s/tumor_/T/'|tr "\n" " "`;
    mv ${f} ${file} ;
    done;

## 2. Quality assessment and control (Optional exercise: not needed for exercise)

   Run FastQC on your fastq files before and after trimming:

```
    fastqc *.fastq.gz
```

## 3. De novo assembly through Trinity (Optional exercise: transcriptiome assembly is available in exercise folder)
Trinity is one of the RNASeq assembler; designed specifically for transcriptome assembly. Trinity combines three independent software modules: Inchworm, Chrysalis, and Butterfly,applied sequentially to process large volumes of RNAseq reads. Trinity assembles a transcriptome by first extending individual RNA-seq reads into longer contigs, building many de Bruijn graphs from these contigs, and then deriving all the splicing-isoform-representing paths in each graph. One of the good things about the Trinity toolkit is that it allows post assembly analysis i.e. assembly evaluation, quantification and differential expression analysis. Trinity latest version can be found [here](https://github.com/trinityrnaseq/trinityrnaseq/releases)

Make a transcriptome assembly through extracted illumina reads
```
	Trinity --seqType fq --left \
	--left NR1_r1.fastq.gz,NR2_r1.fastq.gz,NR3_r1.fastq.gz,TR1_r1.fastq.gz,TR2_r1.fastq.gz,TR3_r1.fastq.gz \
	--right NR1_r2.fastq.gz,NR2_r2.fastq.gz,NR3_r2.fastq.gz,TR1_r2.fastq.gz,TR2_r2.fastq.gz,TR3_r2.fastq.gz \
	--CPU 16 --max_memory 100G --full_cleanup
```

## 4. Transcript abundance estimation

For transcriptome abundance estimation, Trinity include alignment-based methods (reads aligned to the transcript assembly i.e. RSEM and eXpress) and alignment-free methods ( k-mer based abundances i.e.kallisto and salmon). Good thing is that Trinity comes with a script to facilitate running your choice tools to quantify transcript abundance.

### 4.1 Copy Trinity assembly and gene-transcript mapping file from Day07 folder
```
     cp ~/share/Day07/Trinity.fasta.gene_trans_map ./
     cp ~/share/Day07/Trinity.fasta ./
```

Prepare a tab-delimited text file indicating biological replicate and file relationships i.e. samples.txt

|Condition|Replicate|FR|RR|
|---|---|---|---|
|Normal|Nrep1|NR1_r1.fastq.gz|NR1_r2.fastq.gz|
|Normal|Nrep2|NR2_r1.fastq.gz|NR2_r2.fastq.gz|
|Normal|Nrep3|NR3_r1.fastq.gz|NR3_r2.fastq.gz|
|Tumor|Trep1|TR1_r1.fastq.gz|TR1_r2.fastq.gz|
|Tumor|Trep2|TR2_r1.fastq.gz|TR2_r2.fastq.gz|
|Tumor|Trep3|TR3_r1.fastq.gz|TR3_r2.fastq.gz|

### 4.2 Prepare reference for alignment and read count
```
	$TRINITY_HOME/util/align_and_estimate_abundance.pl --transcripts Trinity.fasta \
	--est_method RSEM --aln_method bowtie2 --trinity_mode --prep_reference --out_dir ./
```

### 4.3 Run read mapping and abundance estimation
```
Essential Input
--transcripts: Genome/transcript fasta file
--seqType:fq|fa

If Paired-end:
--left: FR.fastq
--right: RR.fastq
OR
Single-end
--single: single.fastq

--samples_file:samples.txt

--est_method:
alignment_based:  RSEM|eXpress       
alignment_free: kallisto|salmon
```
**Abundance estimation using RSEM:**
RSEM uses strategy of expectation maximization to assign reads according to maximum likelihood estimates. The script will use Bowtie aligner to align reads, and RSEM will estimate expression values for each transcripts individually for each replicate. 

```
	$TRINITY_HOME/util/align_and_estimate_abundance.pl --transcripts Trinity.fasta --seqType fq 
        --left NR1_r1.fastq.gz --right NR1_r2.fastq.gz --thread 2\
	    --est_method RSEM --aln_method bowtie2 --output_dir NR1
```
RSEM output: RSEM generates two output files containing the abundance estimation information andTop lines of files shown below in table.

````
    RSEM.genes.results : EM read counts on a per-Trinity-gene
    RSEM.isoforms.results : EM read counts per Trinity transcript 
````

| transcript_id(s)  | gene_id  | length  | effective_length  | expected_count  | TPM  | FPKM |
| ----  | ----  | ----  | ----  | ----  | ----  | ---- |
| TRINITY_DN0_c0_g1_i1  | TRINITY_DN0_c0_g1_i1  | 476.00  | 280.08  | 1.00  | 14.02  | 16.01 |
| TRINITY_DN10000_c0_g1_i1  | TRINITY_DN10000_c0_g1_i1  | 391.00  | 195.11  | 1.00  | 20.12  | 22.98 |
| TRINITY_DN10001_c0_g1_i1  | TRINITY_DN10001_c0_g1_i1  | 343.00  | 147.21  | 0.00  | 0.00  | 0.00 |
| TRINITY_DN10003_c0_g1_i1  | TRINITY_DN10003_c0_g1_i1  | 208.00  | 22.28  | 0.00  | 0.00  | 0.00 |
| TRINITY_DN10004_c0_g1_i1  | TRINITY_DN10004_c0_g1_i1  | 585.00  | 389.07  | 3.00  | 30.28  | 34.58 |
| TRINITY_DN10005_c0_g1_i1  | TRINITY_DN10005_c0_g1_i1  | 407.00  | 211.10  | 2.00  | 37.20  | 42.49 |
| TRINITY_DN10006_c0_g1_i1  | TRINITY_DN10006_c0_g1_i1  | 646.00  | 450.07  | 1.00  | 8.72  | 9.96 |
| TRINITY_DN10007_c0_g1_i1  | TRINITY_DN10007_c0_g1_i1  | 577.00  | 381.07  | 1.00  | 10.30  | 11.77 |
| TRINITY_DN10008_c0_g1_i1  | TRINITY_DN10008_c0_g1_i1  | 268.00  | 73.58  | 0.00  | 0.00  | 0.00 |
| TRINITY_DN10009_c0_g1_i1  | TRINITY_DN10009_c0_g1_i1  | 626.00  | 430.07  | 1.00  | 9.13  | 10.43 |


To facilitate running of multiple library, its good to make a script
  
```     
        #!/bin/bash
	for f in *_r1.fastq.gz; do file=${f%_*}; echo $file; tail1=_r1.fastq.gz; tail2=_r2.fastq.gz; $TRINITY_HOME/util/align_and_estimate_abundance.pl --seqType fq --transcripts Trinity.fasta --est_method RSEM --aln_method bowtie2 --l
eft $file$tail1 --right $file$tail2 --thread 2 --output_dir $file; done; 


```

Mapping of all fastq files will take time. But, we can get the rest of the files from the pre-computed example data
     
       cp ~/share/Day07/RSEM/*

Before moving further, we will change name of gene count files
```
	for f in TR*/*.isoforms.results ; do  DIR=$(dirname $f); echo $DIR; tail=.isoforms.results; cp $f $DIR$tail; 
        for f in NR*/*.isoforms.results ; do  DIR=$(dirname $f); echo $DIR; tail=.isoforms.results; cp $f $DIR$tail;  done; done;
```
Similarly, you can do it for gene count files


**Abundance estimation by using Salmon:** Salmon is a new tool for the estimation of transcript expression. It is very accurate and fast. To run Salmon, a FASTA file containing your reference transcripts and a FASTQ files containing your reads. Try to running salmon in separate folder for the sake of comparison.

```
mkdir Salmon && cd Salmon
cp ../Trinity.fasta ./

$TRINITY_HOME/util/align_and_estimate_abundance.pl --seqType fq --transcripts Trinity.fasta --est_method salmon  --seqType fq --prep_reference --output_dir ./

```

Prepare a tab-delimited text file indicating biological replicate and file relationships i.e. samples_salmon.txt in side Salmon folder

|Condition|Replicate|FR|RR|
|---|---|---|---|
|Normal|Nrep1|../NR1_r1.fastq.gz|../NR1_r2.fastq.gz|
|Normal|Nrep2|../NR2_r1.fastq.gz|../NR2_r2.fastq.gz|
|Normal|Nrep3|../NR3_r1.fastq.gz|../NR3_r2.fastq.gz|
|Tumor|Trep1|../TR1_r1.fastq.gz|../TR1_r2.fastq.gz|
|Tumor|Trep2|../TR2_r1.fastq.gz|../TR2_r2.fastq.gz|
|Tumor|Trep3|../TR3_r1.fastq.gz|../TR3_r2.fastq.gz|

Now run script for alignment and quantification.
```
TRINITY_HOME/util/align_and_estimate_abundance.pl --seqType fq --transcripts ../Trinity.fasta --est_method salmon  --seqType fq --prep_reference --output_dir ./
```

Output: You will have two output files after run:
```
quant.sf : transcript abundance estimates 
quant.sf.genes : gene-level abundance estimates 
```
Salmon format of output with key essential metrics:

| Name  | Length  | EffectiveLength  | TPM  | NumReads |
| ----  | ----  | ----  | ----  | ---- |
| TRINITY_DN9416_c0_g1_i1  | 237  | 68.925  | 36.771692  | 1.000000 |
| TRINITY_DN9446_c0_g1_i1  | 290  | 116.886  | 21.683352  | 1.000000 |
| TRINITY_DN9487_c0_g1_i1  | 228  | 61.580  | 0.000000  | 0.000000 |
| TRINITY_DN9436_c0_g1_i1  | 307  | 133.281  | 0.000000  | 0.000000 |
| TRINITY_DN9463_c0_g1_i1  | 304  | 130.370  | 0.000000  | 0.000000 |
| TRINITY_DN9489_c0_g1_i1  | 220  | 55.296  | 45.834966  | 1.000000 |
| TRINITY_DN9421_c0_g1_i1  | 256  | 85.307  | 29.710052  | 1.000000 |
| TRINITY_DN9438_c0_g1_i1  | 503  | 328.152  | 46.340893  | 6.000000 |
| TRINITY_DN9461_c0_g1_i1  | 239  | 70.603  | 0.000000  | 0.000000 |


### 4.4 Gene and transcript expression matrices of samples
We will make combine gene and transcript count for samples and perform normalization through Trinity toolkit script abundance_estimates_to_matrix.pl. First we list genes/isofroms files through unix command
```
    ls |grep "genes"|tr "\n" " "
```

Trinity script support two type normalization i.e. TMM and UpperQuartile. Now we can execute script to generate raw count and normalized matrix bu using either of method.


Essential Parameters:

--est_method: RSEM|eXpress|kallisto|salmon (For exercise only RSEM and salmon)

--gene_trans_map: generated during mapping step with extension ".gene_trans_map"


```
$TRINITY_HOME/util/abundance_estimates_to_matrix.pl --est_method RSEM \
Nrep1.genes.results Nrep2.genes.results Nrep3.genes.results Trep1.genes.results Trep2.genes.results Trep3.genes.results --gene_trans_map Trinity.fasta.gene_trans_map
```

Output: Script generate two output files

Raw Count: RSEM.gene.counts.matrix/RSEM.isoforms.counts.matrix


| Transcripts  | Nrep1  | Nrep2  | Nrep3  | Trep1  | Trep2  | Trep3 |
| ---  | ---  | ---  | ---   | ---  | ---  | ---  |
| TRINITY_DN1959_c0_g3_i1  | 7.00  | 3.00  | 2.00  | 8.00  | 5.00  | 2.00 |
| TRINITY_DN7093_c0_g1_i1  | 4.00  | 2.00  | 1.00  | 0.00  | 0.00  | 0.00 |
| TRINITY_DN7456_c0_g1_i1  | 1.00  | 3.00  | 0.00  | 2.00  | 1.00  | 1.00 |
| TRINITY_DN10426_c0_g1_i1  | 0.00  | 0.00  | 0.00  | 0.00  | 1.00  | 0.00 |
| TRINITY_DN2030_c1_g1_i2  | 0.00  | 0.00  | 0.00  | 1.00  | 1.00  | 0.00 |
| TRINITY_DN17_c0_g1_i1  | 1.00  | 1.00  | 0.00  | 0.00  | 0.00  | 0.00 |
| TRINITY_DN5616_c0_g1_i1  | 1.00  | 3.00  | 3.00  | 0.00  | 0.00  | 0.00 |
| TRINITY_DN6991_c0_g1_i1  | 0.00  | 0.00  | 0.00  | 1.00  | 2.00  | 0.00 |
| TRINITY_DN2064_c5_g12_i1  | 0.00  | 1.00  | 0.00  | 3.00  | 2.00  | 1.00 |




Normalized Count Matrix: RSEM.gene.TMM.EXPR.matrix/RSEM.isoforms.TMM.EXPR.matrix 


| Transcripts | Nrep1  | Nrep2  | Nrep3  | Trep1  | Trep2  | Trep3 |
| ---  | ---  | ---  | ---  | ---  | ---  | --- |
| TRINITY_DN1959_c0_g3_i1  | 56.394  | 24.351  | 17.910  | 62.554  | 37.675  | 16.092 |
| TRINITY_DN7093_c0_g1_i1  | 93.475  | 46.972  | 25.859  | 0.000  | 0.000  | 0.000 |
| TRINITY_DN7456_c0_g1_i1  | 31.210  | 93.974  | 0.000  | 58.319  | 28.035  | 29.835 |
| TRINITY_DN10426_c0_g1_i1  | 0.000  | 0.000  | 0.000  | 0.000  | 80.908  | 0.000 |
| TRINITY_DN2030_c1_g1_i2  | 0.000  | 0.000  | 0.000  | 31.244  | 30.023  | 0.000 |
| TRINITY_DN17_c0_g1_i1  | 38.320  | 38.425  | 0.000  | 0.000  | 0.000  | 0.000 |
| TRINITY_DN5616_c0_g1_i1  | 35.626  | 107.199  | 117.856  | 0.000  | 0.000  | 0.000 |
| TRINITY_DN6991_c0_g1_i1  | 0.000  | 0.000  | 0.000  | 57.095  | 109.506  | 0.000 |
| TRINITY_DN2064_c5_g12_i1  | 0.000  | 13.266  | 0.000  | 38.027  | 24.411  | 13.017 |


## 5. Evaluation of biological replicates of samples

RNA sequence generation is chain of steps. So, it is very important to examine any confounding issues caused in whole process. Conceptually, replicates should be more similar to each other than different replicate of other samples because we assuming that the signal in the data is more stronger than noise. Trinity facilitate evaluation of replicate through 'PtR' script which generate various charts and plots based on a matrix input file in pdf format.

### 5.1 Compare your replicates within sample

Run PtR script to compare your biological replicates of samples:
```
$TRINITY_HOME/Analysis/DifferentialExpression/PtR -m matrix.counts.matrix -s samples.txt  --log2 --compare_replicates 
```
Output: Script will generate one pdf report for each of our sample. View each of these pdf-formatted reports in your browser or terminal. Each sample file contains: Sum of mapped fragment/replicates, Pairwise scatter plot of log2(read counts)/transcript, Pairwise MA plots (M = log2(avg. read counts), A = log2(difference in read counts)) and Pearson correlation between replicates

```
$ xdg-open Tumor.rep_compare.pdf 
OR 
$ gnome-open Tumor.rep_compare.pdf
```
### 5.2 Compare your replicates across all samples
PtR script generate a replicate correlation plot which contains all replicates across all samples:

```
$TRINITY_HOME/Analysis/DifferentialExpression/PtR -m matrix.counts.matrix -s samples.txt --log2 --sample_cor_matrix

```

### 5.3 Comparing samples through PCA

```
 $TRINITY_HOME/Analysis/DifferentialExpression/PtR -m matrix.counts.matrix -s samples.txt --log2 --CPM --prin_comp 3
```

Make your own interpretation for replicate evaluation through all the generated results.


## 6. Differential Gene Expression Analysis
Differentially expressed transcripts or genes will be identified through running run_DE_analysis.pl script of Trinity pipeline. Script will perform pairwise comparisons among samples. We will use gene/transcripts.counts.matrix file to analyze transcripts.


```
Input: 
--method: DESeq2/edgeR
--matrix: Raw count matrix
--samples_file: Name of sample files

$TRINITY_HOME/Analysis/DifferentialExpression/run_DE_analysis.pl --method DESeq2 --matrix RSEM.isoform.counts.matrix --samples_file samples.txt 

```

Output 
The output DE analysis can be found in the output directory you specified (Default directory name is used method name). File with extension .DE_results contains log fold change and statistical significance of Transcripts

```
cd Folder_name
ls 
RSEM.gene.counts.matrix.Normal_vs_Tumor.DESeq2.DE_results.MA_n_Volcano.pdf
RSEM.gene.counts.matrix.Normal_vs_Tumor.DESeq2.DE_results    
```
Next step in analyzing differential expression is to extract most differentially expressed transcripts with significant FDR and fold-change parameters and cluster the transcripts according to their patterns of differential expression across the samples. 

```
$TRINITY_HOME/Analysis/DifferentialExpression/analyze_diff_expr.pl --matrix ../RSEM.isoform.TMM.EXPR.matrix --samples ../samples.txt 
```

**Exercise:**

Generate list of differentially expressed gene at log2foldchange 2 and p-value cut-off 0.05 for below given combination and report a list of overlapping DEGs.

1) Abundance estimation by RSEM, TMM cross_sample_norm and DESeq2
2) Abundance estimation by RSEM, UpperQuartile cross_sample_norm and DESeq2
3) Abundance estimation by Salmon, TMM cross_sample_norm and DESeq2
4) Abundance estimation by Salmon, UpperQuartile cross_sample_norm and DESeq2


**Bibliography**

    Trinity: https://github.com/trinityrnaseq/trinityrnaseq/wiki
    RSEM: https://github.com/deweylab/RSEM/blob/master/README.md
    Salmon: http://salmon.readthedocs.io/en/latest/salmon.html
    DESeq2: http://bioconductor.org/packages/release/bioc/manuals/DESeq2/man/DESeq2.pdf


