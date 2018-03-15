# Differential Gene Expression Practical

### The following details the steps involved in:
* Generating a de novo RNASeq assembly using the Trinity
* Evaluating the quality of the assembly 
* Quantifying transcript expression levels
* Identifying differentially expressed (DE) transcripts

### About Trinity
Trinity is one of the RNASeq assembler; designed specifically for transcriptome assembly. Trinity combines three independent software modules: Inchworm, Chrysalis, and Butterfly,applied sequentially to process large volumes of RNA-seq reads.Trinity assembles a transcriptome by first extending individual RNA-seq reads into longer contigs, building many de Bruijn graphs from these contigs, and then deriving all the splicing-isoform-representing paths in each graph. One of the good things about the Trinity is that it allows post assembly analysis i.e. assembly evaluation, quantification and differential expression analysis.
Trinity latest version can be found here :https://github.com/trinityrnaseq/trinityrnaseq/releases

About the Tutorial
This tutorial uses a small part of dataset of original dataset and a de novo assembly already generated. So, someone  have the opportunity to complete an assembly without using whole dataset.

About the data
The data used in this tutorial are from SRR1221220, which is a RNAseq dataset from the Japanese fire belly newt (Cynops pyrrhogaster). This is what I did, before the class.

    Assembled the full dataset using the ORP
    Quantitated gene expression using Salmon
    Extracted out 50 of the highest expression transcripts (numbers 451-500 to be exact).
    Mapped the reads to the fasta file of those 50 contigs using bwa mem, producing a SAM file.
    Used Picard to move from SAM to fastq
    Extracted a random 80,000 read pairs from the larger fastq using seqtk.


 


