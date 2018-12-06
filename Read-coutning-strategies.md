########## 5. ReadMapping ###########################
rsem-prepare-reference --gtf /home/sandeep/SRNA/Genome/Pi.gtf --star -p 10 /home/sandeep/SRNA/Genome/Pi.fna Pi

find /home/sandeep/SRNA/Nesoni/SortMeRNA_New -name "*NotAligned.fq"|sort|while read READ_FW; do FILEBASE=$(basename "${READ_FW%.fq}"); sampleId=$(echo $FILEBASE|awk -F "_" '{print $1}' ); echo $READ_FW $FILEBASE $sampleId; rsem-calculate-expression --phred64-quals -p 24 $READ_FW Pi $sampleId --output-genome-bam --star; done;




#### Abundance estimation for NB and Pi ##################
featureCounts -g gene_id -T 10 -O -s 1 -M -a ../Genome/Pi.gff -o Star_Pi ../Mapping/STAR/Pi/*.bam
featureCounts -g gene_id -T 10 -O -s 1 -M -a ../Genome/Pi.gtf -o Star_Pi ../Mapping/STAR/Pi/*.bam




### 05/05/2018
 htseq-count ../Mapping_Uniq/*bam ../Genome/NB_GV101_GMannotation_modified.gtf -f bam -m union >htSeq_count_uniq



