Exercise 3: Simulating NGS datasets (Optional)
DNA

Download dwgsim from http://sourceforge.net/projects/dnaa/files/ to the working_directory and uncompress it and compile it:

tar -zxvf dwgsim-0.1.10.tar.gz
cd dwgsim-0.1.10
make

Check options by executing:

./dwgsim

Then you can simulate 2 million reads of 150bp with a 2% if mutation executing:

./dwgsim-0.1.11/dwgsim -1 150 -2 150 -y 0 -N 2000000 -r 0.02 ../data/Homo_sapiens.GRCh37.75.dna.chromosome.21.fa ../data/dna_chr21_100_low/dna_chr21_100_verylow

RNA-seq

BEERS is a perl-based program, no compilation is needed, just download it from here http://www.cbil.upenn.edu/BEERS and uncompress it:

tar xvf beers.tar