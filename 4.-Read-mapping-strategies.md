# Short Read Alignment

Once the raw read quality has been assessed and controlled sufficiently, the reads can be aligned to a reference. This process is an extremely active field of research and novel aligners are frequently published. There is, no “silver bullet” and the choice of aligners will be dependent on the reference to be used (genome or transcriptome), the data type (short vs. longer reads) and the available computational power, among other factors. 

Most recent aligners use either BWT (Burrows M 1994) (Burrows-Wheeler transformation) or MEM (Khan et al. 2009) (Maximum Exact Matches) to perform alignment. Older generation alignment algorithms relied on a spliced-seed approach (Heng Li and Homer 2010). The numerous implementations of these different strategies all come with a myriad of options that may significantly affect the alignment outcome. Selecting the most accurate aligner and determining the optimal parameter set for a project can often represent a small project in itself. 

Hence, in the following, we exemplify using aligners that we have incorporated in our processing pipeline based on internal benchmarking for our most common experimental setup: tree genome / transcriptome, Illumina HiSeq 2500, 101bp PE sequencing. The aligner of choice varies based on the type of reference available for the project: For genome based alignment of RNA-Seq data we use STAR, a MEM based aligner - it actually uses MMP (maximum mappable prefix, a variation of MEM); for alignment of RNA-Seq data to a reference transcriptome (Dobin et al. 2013) we use either bowtie (version 1, BWT FM-index based, (Langmead et al. 2009)) or the BWT FM-index or MEM implementations of BWA(H. Li and Durbin 2010), (H. Li and Durbin 2009).


## Alignment to the genome /Transcriptome

### 1. Burrows - Wheeler transform (BWT): suffix/prefix tries based mapper bowtie/bowtie2

When using other aligners, you will need to multi-map the reads back to the transcriptome. In this example I will use bowtie. The bowtie option --all means that all alignments are reported. If you have a large dataset, you might like to limit the number of reported alignment to a large (but finite) number, as this will be faster and the resulting bam files will be smaller. In bowtie you could do this with -k 40 (40 reported alignments).

In the paper, and this example, we map the reads back as pair-end, meaning that if only one read end maps to a transcript and not both, neither is reported. There may be some disadvantages in this, but we have not experimented with it. Feel free to try different mapping options, such as single-end and let us know if it makes a difference!

```
# Build the bowtie index:
bowtie-build Trinity.fasta Trinity

# Map each file to the transcriptome. Here is a short bash script for doing that:

FILES=`ls SRR*_P1.fastq | sed 's/_P1.fastq//g'`
for F in $FILES ; do
R1=${F}_P1.fastq
R2=${F}_P2.fastq
bowtie --all -S Trinity -1 $R1 -2 $R2 > ${F}.sam  
samtools view -S -b ${F}.sam > ${F}.bam
done
```

###  Bowtie2
Bowtie2 is an ultrafast and memory-efficient tool for aligning sequencing reads to long reference sequences. It is particularly good at aligning reads of about 50 up to few 100s. Bowtie2 indexes the genome with an FM Index to keep its memory footprint small: for the human genome, its memory footprint is typically around 3.2 GB. Bowtie 2 supports gapped, local, and paired-end alignment modes.

```
# create the index by executing
bowtie2-build Genome/Homo_sapiens.GRCh37.75.dna.chromosome.21.fa 

#Mapping SE reads with Bowtie2 

bowtie2 -q -p 4 -x index_file -U Trim/dna_chr21_100_hq_read1.fastq -S Mapping/bowtie2/dna_chr21_100_hq_se.sam

#Mapping SE reads with Bowtie2 
bowtie2 -q -p 4 -x index_file -1 Trim/chr21_read1.fastq -2 Trim/chr21_read2.fastq -S Mapping/bowtie2/dna_chr21_100_hq_pe.sam

```

### 2. Star Algorithms ###
Maximal mappable pre-fix search in STAR algorithms

#### Indexing the genome

First, the genome needs to be indexed. This is performed using the following command:
```
mkdir -p Genome/PK_Index Genome/NB_Index
STAR --runThreadN 5 --runMode genomeGenerate --genomeDir Genome/PK_Index --genomeFastaFiles Genome/GCA_000333075.2_PhyKer238_432v2_genomic.fna --sjdbGTFfile GENOME/GTF/genome.gtf --sjdbOverhang 100

```
genomeDir: parameter specifies the output directory for the index, 
genomeFastaFiles: specifies the genome FASTA file path and sjdbGTFfile the file path of the gene annotation file 

It can be retrieved from EnsEMBL/UCSC in gff3 format, to be converted in gtf format. We also provide an additional option that would need to be edited depending on your sequencing read length like sjdbOverhang 100; we selected 100 as our longest reads are 101bp long - see the STAR manual for the rationale behind this.

### Performing the alignment
Once the genome index is built, we can align our sample reads to it. This is achieved as follows:
```
mkdir Mapping/Star
cd Mapping/Star
STAR --genomeDir PK_Index --readFilesIn $R1 $R2 --runThreadN 24 --sjdbGTFfile \ 
Genome/GCA_000333075.2_PhyKer238_432v2_genomic.all.gff --outFileNamePrefix Mapping/filename \
--outFilterMismatchNoverLmax 0.02 --outFilterMatchNmin 17 --outFilterScoreMinOverLread 0.5 \
--alignIntronMax 1 --sjdbGTFtagExonParentTranscript Parent --outFilterMultimapNmax 1 \
--outSAMtype BAM SortedByCoordinate --outWigType bedGraph --quantMode GeneCounts --seedSearchStartLmax 18
```
where there are a number of additional parameters: 

--alignIntronMax is important to specify so that STAR does not try to align split reads across a distance greater than 
--outFileNamePrefix sets the path and prefix to where the results will be written
--outSAMtype BAM SortedByCoordinate

We provide a few additional parameters that may require adjustment based on your data: As you can see, we provide many more arguments, which you can lookup in the STAR manual; STAR is highly configurable!

## Post-processing the alignment result files

STAR returns a number of result files:
1. *STARAligned.sortedByCoord.out.bam: SAM file that contains the alignment in SAM format (Li et al, 2009).
2. two FASTQ files containing the forward and reverse unmapped reads:
3. a number of sample-sortmerna-trimmomatic-STARLog.* log files
4. a number of sample-sortmerna-trimmomatic-SJ.* files containing splice junction information.
5. Log.final.out: contain details the alignment rate, percentage of uniquely/multiple aligning reads, rate of mismatches, INDELs identified in the reads, etc
6. SJ.out.tab: information in tabular format, all the EEJs identified by STAR and whether these exist in the provided gff3 file or if they are novel. This is an extremely useful resource that can be used to identify possible new transcript splice variants. One needs to keep in mind that transcription, as all biological processes, is a stochastic process and as such, there will be miss-spliced transcripts present at a low frequency in any RNA-Seq sample that has been sequenced to adequate depth. Hence novel identified junctions might represent low-frequency genuine transcription as well as noise.

The BAM format is very efficient for computers to work with, but as a binary file format, it is unreadble to humans. 
If you would like to take a look at the alignments, you can do so using samtools:
```
samtools view ~/star/202_subset-sortmerna-trimmomatic-STARAligned.sortedByCoord.out.bam | head

The sorted BAM file is then indexed

    samtools index ~/star/202_subset-sortmerna-trimmomatic-STARAligned.sortedByCoord.out.bam
```

### Merging of Star result into MultiQC results
MultiQC understands STAR log files and can be used to plot the data nicely.

```
mkdir ~/star_logs
cp ~/star/*Log.final.out ~/star_logs
cd ~/star_logs
multiqc

```
### 3 Pseudo-alignment and read quantification with Kallisto

Kallisto is a fairly recent program that makes heavy use of k-mer hash tables and De-Bruijn graphs to “pseudo-align” reads (Bray et al. 2016). This means that Kallisto does not map a read to a given position in a genome/transcriptome, but rather to an abstract representation of a transcript. Kallisto then performs a likelihood estimation and expectation maximization algorithms to calculate a count and - at request - bootstraps a confidence value.

```
Step 1 is to create the Kallisto index from a transcriptome:

mkdir -p Mapping/Kallistro
kallisto index -i Potri03-synthetic-transcripts.idx Genome/Potri03-synthetic-transcripts.fa

Next we can quantify the input data using this newly created index:

    mkdir ~/kallisto
    cd ~/kallisto
    find ../trimmomatic -name "*trimmomatic_[12].fq.gz" | sort | head -n 4 | while read FW_READ
    do
      read RV_READ
      FILEBASE=$(basename "${FW_READ%_1.fq.gz}")
      kallisto quant -i ../Potri03-synthetic-transcripts.idx -b 100 \
      -o . -t 16 "$FW_READ" "$RV_READ"

      # Kallisto doesn't let us specify an output filename so we rename all 
      # output files
      mv "abundance.tsv" $FILEBASE-"abundance.tsv"
      mv "abundance.h5" $FILEBASE-"abundance.h5"
      mv "run_info.json" $FILEBASE-"run_info.json"
    done

The option -b 100 performs a bootstrap confidence estimation using 100 iterations.

```

Kallisto outputs several files:

abundance.tsv: This file is the main file of interest as it contains transcript counts, tpm, etc.
abundance.h5: This file contains the bootstrap values so confidence intervals can be estimated for the gene counts
run_info.json: This is a file containing the parameters supplied to Kallisto


We could modify the k-mer size using the -k option. This is - however - often a very sensitive parameter in k-mer/hash based applications. Lower values will provide higher sensitivity, but lower specificity and vice versa for higher values of k. The optimal choice for a k-mer would be the longest read length without a single mismatch due to natural polymorphisms or technical artefacts. In practise, this is very difficult to estimate unless you have access to a large pool of population genomics data.


### With salmon

Salmon is a fast aligner for quantifying transcript abundances. For the purposes of corset, we can use one of salmon's outputs called equivalence classes to cluster transcripts and provide gene-level abundances. 

```
1. To run salmon, start by indexing the assembled transcriptome:

salmon index --index Trinity --transcripts Trinity.fasta

Then quantify the reads (it's very important to specify the --dumpEq flag, so the equivalence classes are output):

FILES=`ls SRR*_P1.fastq | sed 's/_P1.fastq//g'`
for F in $FILES ; do
R1=${F}_P1.fastq
R2=${F}_P2.fastq
salmon quant --index Trinity --libType IU --dumpEq -1 $R1 -2 --output ${F}.out
done

```

The relevant files will be called eq_classes.txt in the subdirectory aux_info. You can adjust the salmon option for your own dataset, for example the library type or the number of threads.
