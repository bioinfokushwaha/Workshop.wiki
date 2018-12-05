













find Raw_samples -name "*.fq.gz"|sort|while read READ_FW; do FILEBASE=$(basename "${READ_FW%.fq.gz}"); echo $READ_FW $FILEBASE; cutadapt -a TGGAATTCTCGGGTGCCAAGG --trimmed-only --minimum-length=18 $READ_FW --cut=4 -o Trim/$FILEBASE".fq"; done 