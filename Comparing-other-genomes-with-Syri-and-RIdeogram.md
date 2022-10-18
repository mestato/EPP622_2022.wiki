## Background

Today we'll be comparing hap1 of the _Cornus florida_ 'Cherokee Brave' (flowering dogwood) genome to the _Nyssa sinensis_ (chinese tupelo) genome using RIdeogram. We'll also use SyRI again to compare just chromosome 9 of our _Cornus florida_ 'Cherokee Brave' (flowering dogwood) genome to chromosome 9 of the _Cornus kousa_ 'K2' (kousa dogwood) genome I'm working on.

## Install RStudio

Download [RStudio](https://www.rstudio.com/products/rstudio/download/). Scroll about halfway down the page to this section and follow the instructions:

<img width="1183" alt="Screen Shot 2022-10-17 at 7 31 28 PM" src="https://user-images.githubusercontent.com/59701737/196302526-0ae17898-1f92-4f21-9f47-e56987664496.png">

It should detect whether you're using mac or windows.

## RIdeogram
### Visualize _Nyssa sinensis_ vs. _Cornus florida_ 'Cherokee Brave'

Make another directory in your `long_read` folder

```
mkdir 7_rideogram
cd 7_rideogram
```
Link the genomes to this folder
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/7_rideogram/*fasta .
```

Align the _Nyssa sinensis_ genome to the _Cornus florida_ 'Cherokee Brave' genome with minimap2.
```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -cx asm10 \
        -t 3 \
        CherokeeBrave_3.0.0_Hap1.Chr.fasta \
        nyssa_genome.fasta  \
        > Hap1-vs-nyssa.paf
```
Copy the create_rideogram python scripts. These custom scripts make the inputs for RIdeogram, which is an R package.
```
cp /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/8_rideogram/*py .
```
Let's check them out and then run them!
```
nano create_rideogram_karyotype.py
nano create_rideogram_paf_linkage.py

python3 create_rideogram_karyotype.py
python3 create_rideogram_paf_linkage.py
```
Copy the .txt files to desktop (or wherever you want to save it) to be able to run RIdeogram in RStudio
```
## Run from a terminal opened up to your desktop
scp <your username>@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis/<your username>/long_read/8_rideogram/*txt .

## or if you have the zsh shell:
scp <your username>@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis/<your username>/long_read/8_rideogram/'*txt' .
```
Open up RStudio and paste this into the Rscript:
```
require('RIdeogram')
setwd('<your working directory>') 

karyotype = read.table('Hap1-vs-nyssa.karyotype.txt', sep='\t', header=TRUE)
links = read.table('Hap1-vs-nyssa.links.txt', sep='\t', header=TRUE)
ideogram(karyotype = karyotype, synteny = links,  width = 340, output = "Hap1-vs-nyssa.svg")
convertSVG("Hap1-vs-nyssa.svg", file="Hap1-vs-nyssa.png", device = "png")
```
You can get your working directory by typing `pwd` in the terminal you ran the scp command in.

Each line can be run by doing Ctrl+Enter on a windows or Command+Enter on a mac. Inspect `Hap1-vs-nyssa.png`.

## SyRI
### Visualize chromosome 9 of _Cornus florida_ 'Cherokee Brave' vs. chromosome 9 of _Cornus kousa_ 'K2'

Make a new directory in your `long_read` directory
```
mkdir 8_syri_K2
cd 8_syri_K2
```
Link files
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/4_busco/hap1_subset_9.fa .
ln -s /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/8_syri_K2/K2_1.0.0_Hap1_Chr09.fasta .
```
Align K2 dogwood chromosome 9 to Cherokee Brave chromosome 9 with minimap2.
```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -ax asm5 \
        --eqx \
        -o ChBrave_hap1-vs-K2_hap1.sam \
        -t 2 \
        hap1_subset_9.fa \
        K2_1.0.0_Hap1_Chr09.fasta \
        >& minimap2_output
```
Convert SAM into BAM format
```
spack load /r67sol
samtools view -b -@ 1 ChBrave_hap1-vs-K2_hap1.sam > ChBrave_hap1-vs-K2_hap1.bam
```
Delete the SAM file to save space
```
rm ChBrave_hap1-vs-K2_hap1.sam
```
Running SyRI on BAM file
```
conda activate syri

syri \
     -c ChBrave_hap1-vs-K2_hap1.bam \
     -r hap1_subset_9.fa \
     -q K2_1.0.0_Hap1_Chr09.fasta \
     -F B --cigar --nc 3

conda deactivate
```
Copy the `genomes.txt` file to your directory.
```
cp /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/8_syri_K2/genomes.txt .
```

Plot figure with plotsr
```
conda activate plotsr

plotsr --sr syri.out --genomes genomes.txt -o ChBrave_hap1-vs-K2_hap1_Chr9.png -H 8 -W 10 -d 300

conda deactivate
```
`scp` the png file to laptop to check out