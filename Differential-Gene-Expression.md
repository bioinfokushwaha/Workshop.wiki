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
$ mkdir RNAseq && cd RNAseq && mkdir Data && cd Data 
$ wget http://genomedata.org/rnaseq-tutorial/practical.tar
```
Unpack the downloaded data. You will have 6 sets (12 files) of paired end fastq files in fastq format.

```
$ tar -xvf practical.tar
$ ls
$cd ..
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
It can be difficult when you have large number of files for processing. So it is better to make a script for reproducible work: Rename.sh
```
   #!/bin/bash
   mkdir Raw
   for f in Data/*.fastq.gz
   do  file=`echo ${f}|sed 's/Data\///;s/hcc1395_//;s/normal_/N/;s/rep/R/;s/tumor_/T/'|tr "\n" " "`;
   mv ${f} Raw/${file} ;
   done;
   ## Deleting two replicate to reduce computational time. But complete results are already computed
   rm Raw/NR3* Raw/NR2* Raw/TR3* Raw/TR2*;

```
## 2. Quality assessment and control (Optional exercise: not needed for exercise)

Run FastQC on your fastq files before and after trimming: Before choose ur nice number and stick with this number for whole workshop

``` 
mkdir -p FastQC/FastQC_Raw
nice -n 0 find Raw -name '*.gz' | xargs fastqc -o FastQC/FastQC_Raw/ -t 1
ls FastQC/FastQC_Raw

```
Trimmomatic will be used for read trimming and quality control: stick with your nice number 

```
# Creating new folder for trimming files
mkdir Trim

# Runing trimming on reads
nice -n 0 find Raw/ -name "*.gz"|grep "_r1"|sort|while read READ_FW; do FILEBASE=$(basename "${READ_FW%.gz}"); Sample=$(echo $FILEBASE|sed 's/_.*//' ); echo $READ_FW $FILEBASE $Sample; \
java -jar /bioinfo/Trimmomatic-0.38/trimmomatic-0.38.jar PE -phred33 Raw/$Sample"_r1.fastq.gz" Raw/$Sample"_r2.fastq.gz" Trim/$Sample"_PE_R1.fq" Trim/$Sample"_SE_R1.fq" Trim/$Sample"_PE_R2.fq" Trim/$Sample"_SE_R2.fq"  \
ILLUMINACLIP:/bioinfo/Trimmomatic-0.38/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36; done 

# Remove single end reads after trimming from Trim folder
rm Trim/*SE* 

# Runing fastqc on trim reads
mkdir -p FastQC/FastQC_Trim
nice -n 0 find Trim -name '*.fq' |xargs fastqc -o FastQC/FastQC_Trim/ -t 1
ls FastQC/FastQC_Trim

```

## 3. Compilation of QA and QC report through multiQC tool
```
mkdir -p MultiQC/MultiQC_Raw
mkdir -p MultiQC/MultiQC_Trim

multiqc FastQC/FastQC_Raw/ -o MultiQC/MultiQC_Raw
multiqc FastQC/FastQC_Trim/ -o MultiQC/MultiQC_Trim/

## Copy ur multiqc raw and trim files from remote server to ur desktop
1. Through scp command
2. Through filezilla 

Assignment: make a brief summary report for your performed QC analysis 
Note: it is recommend to make bash script for QA and QC for reproducible work: QC.sh
```

## 4. De novo assembly through Trinity (Optional exercise: Not needed for exercise)

Trinity is one of the RNASeq assembler; designed specifically for transcriptome assembly. Trinity combines three independent software modules: Inchworm, Chrysalis, and Butterfly,applied sequentially to process large volumes of RNAseq reads. Trinity assembles a transcriptome by first extending individual RNA-seq reads into longer contigs, building many de Bruijn graphs from these contigs, and then deriving all the splicing-isoform-representing paths in each graph. One of the good things about the Trinity toolkit is that it allows post assembly analysis i.e. assembly evaluation, quantification and differential expression analysis. Trinity latest version can be found [here](https://github.com/trinityrnaseq/trinityrnaseq/releases)

Make a transcriptome assembly through extracted illumina reads
```

nice -n 0 $TRINITY_HOME/Trinity --seqType fq \
--left Trim/NR1_PE_R1.fq Trim/NR1_PE_R2.fq Trim/NR2_PE_R1.fq Trim/NR3_PE_R1.fq Trim/TR1_PE_R1.fq Trim/TR1_PE_R2.fq Trim/TR2_PE_R1.fq Trim/TR3_PE_R1.fq \
--right Trim/NR1_PE_R2.fq Trim/NR2_PE_R1.fq Trim/NR2_PE_R2.fq Trim/NR3_PE_R2.fq Trim/TR1_PE_R2.fq Trim/TR2_PE_R1.fq Trim/TR2_PE_R2.fq Trim/TR3_PE_R2.fq \
--CPU 2 --max_memory 10G --full_cleanup

OR
cat Trim/*PE_R1.fq >Left.fq
cat Trim/*PE_R2.fq >Right.fq
nice -n 0 $TRINITY_HOME/Trinity --seqType fq --CPU 2 --max_memory 10G --full_cleanup

Note: In this tutorial, we will use only one replicate of normal and tumour tissues (NR1 and TR1) with CPU=1 and --max_memory 2G.
Please remember your nice number and stick with this before submission of job

```

## 5. Transcript abundance estimation

For transcriptome abundance estimation, Trinity include alignment-based methods (reads aligned to the transcript assembly i.e. RSEM and eXpress) and alignment-free methods ( k-mer based abundances i.e.kallisto and salmon). Good thing is that Trinity comes with a script to facilitate running your choice tools to quantify transcript abundance.

If you don't get executable in path, export the path of bowtie2, RSEM, kallisto and Salmon

export PATH=$PATH:/bioinfo/bowtie2-2.3.4.3-linux-x86_64/
export PATH=$PATH:/bioinfo/RSEM-1.3.1/
export PATH=$PATH:/bioinfo/salmon-0.11.3-linux_x86_64/bin/
export PATH=$PATH:/bioinfo/kallisto_linux-v0.45.0/


### 5.1 Copy Trinity assembly and gene-transcript mapping file from Day5 folder
```
     cp ~/Workshop/Day5/Trinity.fasta* ./
   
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

Note: In this tutorial, one replicate only.

### 5.2 Prepare reference for alignment and read count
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


you can explore other options of script through --help

$TRINITY_HOME/util/align_and_estimate_abundance.pl --help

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
     
       cp /home/training/data/share/Day07/RSEM/*.results ./

Before moving further, we will change name of gene count files
```
	for f in TR*/*.isoforms.results ; do  DIR=$(dirname $f); echo $DIR; tail=.isoforms.results; cp $f $DIR$tail; 
        for f in NR*/*.isoforms.results ; do  DIR=$(dirname $f); echo $DIR; tail=.isoforms.results; cp $f $DIR$tail;  done; done;
```
Similarly, you can do it for gene count files


### 4.4 Gene and transcript expression matrices of samples
We will make combine gene and transcript count for samples and perform normalization through Trinity toolkit script abundance_estimates_to_matrix.pl. First we list genes/isofroms files through unix command
```
    ls |grep "genes"|tr "\n" " "
```

Trinity script support two type normalization i.e. TMM and UpperQuartile. Now we can execute script to generate raw count and normalized matrix bu using either of method.


Essential Parameters:

--est_method: RSEM|eXpress|kallisto|salmon (For exercise only RSEM and salmon)


```
$TRINITY_HOME/util/abundance_estimates_to_matrix.pl --est_method RSEM NR1.isoforms.results NR2.isoforms.results NR3.isoforms.results TR1.isoforms.results TR2.isoforms.results TR3.isoforms.results --out_prefix Isoforms
```

Output: Script generate two output files

Raw Count: RSEM.genes.counts.matrix/RSEM.isoforms.counts.matrix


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




Normalized Count Matrix: Genes.gene.TMM.EXPR.matrix/Isoforms.isoforms.TMM.EXPR.matrix 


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

### Install qvalue pacakge

```
Go to terminal; type R + Enter
Now run below given command to install package
source("https://bioconductor.org/biocLite.R")
biocLite("qvalue")
```

### 5.1 Compare your replicates within sample

Run PtR script to compare your biological replicates of samples:
```
$TRINITY_HOME/Analysis/DifferentialExpression/PtR -m Isoforms.counts.matrix -s samples.txt  --log2 --compare_replicates 
```
Output: Script will generate one pdf report for each of our sample. View each of these pdf-formatted reports in your browser or terminal. 

```
$ xdg-open Tumor.rep_compare.pdf 
OR 
$ gnome-open Tumor.rep_compare.pdf
```
### Result:1. Sum of fragments of replicates: A plot showing the sum of mapped fragments
[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/CountSum.png]]

### Result:2. MA plots of replicates:Pairwise MA plots (x-axis: mean log(CPM), y-axis log(fold_change))
[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/MARep.png]]

### Result:3. Clustering of replicates:Clustering and heatmap by Pearson correlation score
[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/Clustering.png]]



### 5.2 Compare your replicates across all samples
PtR script generate a replicate correlation plot which contains all replicates across all samples:

```
$TRINITY_HOME/Analysis/DifferentialExpression/PtR -m Isoforms.counts.matrix -s samples.txt --log2 --sample_cor_matrix

```

[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/Culstering_Sample.png]]

As we can see in the image, the replicates are more highly correlated within samples than between samples.

### 5.3 Comparing samples through PCA

```
 $TRINITY_HOME/Analysis/DifferentialExpression/PtR -m Isoforms.counts.matrix -s samples.txt --log2 --CPM --prin_comp 3
```

[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/PCARep.png]]

In this PCA image of sampling, the replicates cluster tightly according to sample type, which is very reassuring.



## 6. Differential Gene Expression Analysis
Differentially expressed transcripts or genes will be identified through running run_DE_analysis.pl script of Trinity pipeline. Script will perform pairwise comparisons among samples. We will use gene/transcripts.counts.matrix file to analyze transcripts.


```
Input: 
--method: DESeq2/edgeR
--matrix: Raw count matrix
--samples_file: Name of sample files

$TRINITY_HOME/Analysis/DifferentialExpression/run_DE_analysis.pl --method DESeq2 --matrix Isoforms.counts.matrix --samples_file samples.txt 

```

Output 
The output DE analysis can be found in the output directory you specified (Default directory name is used method name). File with extension .DE_results contains log fold change and statistical significance of Transcripts

```
cd Folder_name
ls 
Isoforms.counts.matrix.Normal_vs_Tumor.DESeq2.DE_results.MA_n_Volcano.pdf
Isoforms.counts.matrix.Normal_vs_Tumor.DESeq2.DE_results    
```
[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/DEMA.png]]

[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/DEVolcano.png]]

Next step in analyzing differential expression is to extract most differentially expressed transcripts with significant FDR and fold-change parameters and cluster the transcripts according to their patterns of differential expression across the samples. 

```
$TRINITY_HOME/Analysis/DifferentialExpression/analyze_diff_expr.pl --matrix ../Isoforms.TMM.EXPR.matrix --samples ../samples.txt 
```

**Exercise:**

Generate list of differentially expressed gene at log2foldchange 2 and p-value cut-off 0.05 for below given combination and report a list of overlapping DEGs.

1) Abundance estimation by RSEM, cross_sample_norm by TMM and DESeq2
2) Abundance estimation by RSEM, cross_sample_norm by UpperQuartile and DESeq2
3) Abundance estimation by RSEM, cross_sample_norm by TMM and edgeR
4) Abundance estimation by RSEM, cross_sample_norm by UpperQuartile and edgeR


**Bibliography**

    Trinity: https://github.com/trinityrnaseq/trinityrnaseq/wiki
    RSEM: https://github.com/deweylab/RSEM/blob/master/README.md
    Salmon: http://salmon.readthedocs.io/en/latest/salmon.html
    DESeq2: http://bioconductor.org/packages/release/bioc/manuals/DESeq2/man/DESeq2.pdf


