Ocean of NGS data is available on www. Before performing any experiment, explore different repositories for your own purpose.

**Sequence Read Archive from NCBI:** stores raw data files in sra format, which FASTQC does not accept. 

**ENA from EBI :** stores raw data files in fastq format.

**Gene Expression Omnibus from NCBI:** stores processed data files from gene-expression related experiments: RNA-Seq, ChIP-Seq.

**ArrayExpress from EBI :** stores processed data files from gene-expression related experiments: RNA-Seq, ChIP-Seq.

## Download NGS dataset from wwww 

####  Exercise 1a: Downloading a data set From EBI 
1. Go to [EBI](https://www.ebi.ac.uk/)
2. Type SRR074262 in the search box
3. Click Search
4. Click the SRA ID on the results page that leads to the actual data of the run
5. To download the data in fastq format scroll to the table at the bottom of the page
6. Right Click the link in the Fastq files (ftp) column and copy download location:
7. wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR074/SRR074262/SRR074262.fastq.gz

#### Exercise 1b: Downloading a data set From NCBI 
1. Go to NCBI
2. Select SRA database and Type SRR074262 in the search box
3. Click Search and click download database
OR download
4. wget ftp://ftp-trace.ncbi.nih.gov/sra/sra-instant/reads/ByRun/sra/SRR/SRR074/SRR074262/SRR074262.sra

### Exercise 2 : Fastq file extraction from SRA file

fastq-dump --split-3  SRR074262.sra 

### Exercise 3 : Reading of fastq files
less Ebi_fastq_file.gz|head -n 12
less Ncbi_fastq_file.gz|head -n 12

Observation: is there any difference between NCBI and EBI fastq files


## Upload NGS dataset from wwww 

**Sequence Read Archive of NCBI:** upload raw fastq files into NCBI 
**ENA from EBI :** upload raw fastq files into ENA.

### Uploading of Raw fastq files into NCBI SRA
1. Create account in [ NCBI ](https://www.ncbi.nlm.nih.gov/account/?back_url=https%3A%2F%2Fwww.ncbi.nlm.nih.gov%2F) and get in ncbi account.
2. click [submit](https://www.ncbi.nlm.nih.gov/) on ncbi home page 
3. Select SRA and press GO
4. Click on New submission

[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/upload1.png]]

Press continue ....... Next

[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/upload2.png]]

Press continue ....... Next

[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/upload3.png]]

Press continue ....... Next

[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/upload4.png]]

Press continue ....... Next

[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/upload5.png]]

Press continue ....... Next

[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/upload6.png]]

Press continue ....... Next

[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/upload7.png]]

Press continue ....... Next

[[https://github.com/bioinfokushwaha/Workshop/blob/master/Image/upload9.png]]


Check details once again in overview page.

## Please don't click submit and delete the created submission project at the end of exercise