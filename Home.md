# Differential Gene Expression Practical

### The following details the steps involved in:
* Generating a de novo RNASeq assembly using the Trinity
* Evaluating the quality of the assembly 
* Quantifying transcript expression levels
* Identifying differentially expressed (DE) transcripts

### About Trinity
Trinity is one of the RNASeq assembler; designed specifically for transcriptome assembly. Trinity combines three independent software modules: Inchworm, Chrysalis, and Butterfly,applied sequentially to process large volumes of RNA-seq reads.Trinity assembles a transcriptome by first extending individual RNA-seq reads into longer contigs, building many de Bruijn graphs from these contigs, and then deriving all the splicing-isoform-representing paths in each graph. One of the good things about the Trinity is that it allows post assembly analysis i.e. assembly evaluation, quantification and differential expression analysis.
Trinity latest version can be found [here](https://github.com/trinityrnaseq/trinityrnaseq/releases)

### About the Tutorial
This tutorial uses a small part of dataset of original dataset and a de novo assembly already generated. So, someone  have the opportunity to complete an assembly without using whole dataset.

### Availability the data
Pair end Illumina data for RNAseq can be obtain from here
[Download](http://genomedata.org/rnaseq-tutorial/practical.tar)
(CB:rnaseq-tutorial)

### 1. Download of RNAseq data
Download the input data to your tutorial working directory by using following unix commands


    $ mkdir $HOME/RNAseq && cd $HOME/RNASeq && mkdir Data && cd Data
    $ wget http://genomedata.org/rnaseq-tutorial/practical.tar

Unpack the downloaded data. You will have 6 sets (12 files) of paired end fastq files in fastq format.

     $ tar -xvf practical.tar
     $ ls

May be it is better to change file name (optional) 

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

If you have large number of file

    #!/bin/bash
    for f in *.fastq.gz
    do  file=`echo ${f}|sed 's/hcc1395_//;s/normal_/N/;s/rep/R/;s/tumor_/T/'|tr "\n" " "`;
    mv ${f} ${file} ;
    done;






### 2. Quality Assessment and control (Optional exercise: not needed)

Try to run FastQC on your fastq files:
fastqc *.fastq.gz

Optional exercise: Compare the FastQC reports for fastq files before and after trimming. All fastqc reports can be generated on the commandline.

cd $RNA_DATA_TRIM_DIR
fastqc *.fastq.gz



