1. Map the reads for each sample to the reference genome:
```
Index creation 
nice -n 1 hisat2-build genome/chrX.fa index/chrX_tran -p 1

Read Mapping
nice -n 1 hisat2 -p 1 --dta -x chrX_data/indexes/chrX_tran -1 chrX_data/samples/ERR188044_chrX_1.fastq.gz -2 chrX_data/samples/ERR188044_chrX_2.fastq.gz -S ERR188044_chrX.sam

nice -n 1 hisat2 -p 1 --dta -x indexes/chrX_tran -1 samples/ERR188104_chrX_1.fastq.gz -2 samples/ERR188104_chrX_2.fastq.gz -S ERR188104_chrX.sam
```
2. Sort and convert the SAM files to BAM

```
nice -n 1 samtools sort -@ 1 -o ERR188044_chrX.bam ERR188044_chrX.sam
nice -n 1 samtools sort -@ 1 -o ERR188104_chrX.bam ERR188104_chrX.sam

```
3.Assemble transcripts for each sample:
```
nice -n 10 stringtie -p 1 -G genes/chrX.gtf -o ERR188044_chrX.gtf ERR188044_chrX.bam -l ERR188044
nice -n 0 stringtie -p 1 -G genes/chrX.gtf -o ERR188104_chrX.gtf -l ERR188104 ERR188104_chrX.bam
```

4. Merge transcripts from all samples:
```
cat mergelist.txt |head -n 2 >mergelist1.txt
stringtie --merge -p 1 -G genes/chrX.gtf -o stringtie_merged.gtf mergelist1.txt
```

5. Examine how the transcripts compare to the reference annotation (optional)

```
nice -n 1 gffcompare –r chrX_data/genes/chrX.gtf –G –o merged stringtie_merged.gtf
```

6. Estimate transcript abundances and create table counts for Ballgown:
```
nice -n 1 stringtie –e –B -p 1 -G stringtie_merged.gtf -o ballgown/ERR188044/ERR188044_chrX.gtf ERR188044_chrX.bam
nice -n 1 stringtie -e -B -p 8 -G stringtie_merged.gtf -o ballgown/ERR188104/ERR188104_chrX.gtf ERR188104_chrX.bam
```
7. Differential expression analysis

```
R
library(ballgown)
library(RSkittleBrewer)
library(genefilter)
library(dplyr)
library(devtools)

## Read phenotype sample data
pheno_data <- read.csv("geuvadis_phenodata.csv")

## Read in expression data
bg_chrX <- ballgown(dataDir = "ballgown", samplePattern="ERR", pData=pheno_data)

## Filter low abundance genes
bg_chrX_filt <- subset(bg_chrX, "rowVars(texpr(bg_chrX)) > 1", genomesubset=TRUE)

## DE by transcript
results_transcripts <-  stattest(bg_chrX_filt, feature='transcript', covariate='sex', 
         adjustvars=c('population'), getFC=TRUE, meas='FPKM')

## DE by gene
results_genes <-  stattest(bg_chrX_filt, feature='gene', covariate='sex', 
         adjustvars=c('population'), getFC=TRUE, meas='FPKM')

## Add gene name
results_transcripts <- data.frame(geneNames=ballgown::geneNames(bg_chrX_filt),
          geneIDs=ballgown::geneIDs(bg_chrX_filt), results_transcripts)

## Sort results from smallest p-value
results_transcripts <- arrange(results_transcripts, pval)
results_genes <-  arrange(results_genes, pval)

## Write results to CSV
write.csv(results_transcripts, "chrX_transcripts_results.csv", row.names=FALSE)
write.csv(results_genes, "chrX_genes_results.csv", row.names=FALSE)

## Filter for genes with q-val <0.05
subset(results_transcripts, results_transcripts$qval <=0.05)
subset(results_genes, results_genes$qval <=0.05)

## Plotting setup
#tropical <- c('darkorange', 'dodgerblue', 'hotpink', 'limegreen', 'yellow')
#palette(tropical)

## Plotting gene abundance distribution
#fpkm <- texpr(bg_chrX, meas='FPKM')
#fpkm <- log2(fpkm +1)
#boxplot(fpkm, col=as.numeric(pheno_data$sex), las=2,ylab='log2(FPKM+1)')

## Plot individual transcripts
#ballgown::transcriptNames(bg_chrX)[12]
#plot(fpkm[12,] ~ pheno_data$sex, border=c(1,2),
#     main=paste(ballgown::geneNames(bg_chrX)[12], ' : ',ballgown::transcriptNames(bg_chrX)[12]),
#     pch=19, xlab="Sex", ylab='log2(FPKM+1)')
#points(fpkm[12,] ~ jitter(as.numeric(pheno_data$sex)), col=as.numeric(pheno_data$sex))

## Plot gene of transcript 1729
#plotTranscripts(ballgown::geneIDs(bg_chrX)[1729], bg_chrX,
#                main=c('Gene XIST in sample ERR188234'), sample=c('ERR188234'))

## Plot average expression
#plotMeans(ballgown::geneIDs(bg_chrX)[203], bg_chrX_filt, groupvar="sex", legend=FALSE)
```
