### 1. View Mapped SAM/BAM file
samtools view test.sam/test.bam

### 2. SAM <-> BAM file
samtools view -bT reference.fa test.sam > test.bam
samtools -h test.bam > test.sam

### 3. Sort BAM file
samtools sort test.bam test_sorted
samtools view -bS file.sam | samtools sort - file_sorted

### 4. Filtering out unmapped reads in BAM files
samtools view -h -F 4 blah.bam > blah_only_mapped.sam

### 5. Extracting SAM entries mapping to a specific loci<br>
#index the bam file first<br>
samtools index test.bam<br>
samtools view test.bam chr1:200000-500000<br>
#all reads mapping on chr1 as another bam<br>
samtools view -b test.bam chr1 > test_chr1.bam<br>

### 6. BAM to Fastq and fasta
samtools fastq SAMPLE.bam > SAMPLE.fastq <br>
samtools fasta SAMPLE.bam > SAMPLE.fasta

### 7. Count number of reads
#number of reads <br>
samtools idxstats in.bam | awk '{s+=$3+$4} END {print s}' <br>
#number of mapped reads <br>
samtools idxstats in.bam | awk '{s+=$3} END {print s}' <br>

### 8.  Merge/concatenate BAMs
samtools cat bam1.bam bam2.bam >bam12.bam

### 9. Bam stats
samtools stats bam_file.bam
