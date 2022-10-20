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
        -cx asm20 \
        -t 3 \
        CherokeeBrave_3.0.0_Hap1.Chr.fasta \
        nyssa_genome.fasta  \
        > Hap1-vs-nyssa.paf
```
Copy the create_rideogram python scripts. These custom scripts make the inputs for RIdeogram, which is an R package.
```
cp /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/7_rideogram/*py .
```
Let's check them out and then run them!
```
nano create_rideogram_karyotype.py
nano create_rideogram_paf_linkage.py
```
Header of `create_rideogram_karyotype.py`:
* `genome1_fasta`: name of target fasta file
* `genome1_name`: name to represent the target genome; will be a label in the final figure
* `genome1_prefix`: prefix of the chromosome number in target fasta file
* `genome2_fasta`: name of query fasta file
* `genome2_name`: name to represent the query genome; will be a label in the final figure
* `genome2_prefix`: prefix of the chromosome number in query fasta file
* `outname`: name of output file

Header of `create_rideogram_paf_linkage.py`
* `paf_file`: name of minimap2 output file (should be a .paf file)
* `col0_prefix`: prefix of the first column in the .paf file (can figure this out with `head` or `less`)
* `col5_prefix`: prefix of the sixth column in the .paf file (can also figure this out with `head` or `less`)
* `out_file`: name of output file
* `qual_val_filter`: minimap2 will assign a quality score to their alignments, this variable sets the minimum quality score of alignments to include in the final figure
* `len_filter`: sets the minimum length of an alignment to include in the final figure

We need biopython to run these, so let's set up a generic biopython environment and then run it!
```
conda create -n biopython
conda activate biopython
conda install -c conda-forge biopython

python3 create_rideogram_karyotype.py
python3 create_rideogram_paf_linkage.py
```

Copy the output .txt files to desktop (or wherever you want to save it) to be able to run RIdeogram in RStudio
```
## Run from a terminal opened up to your desktop
scp <your username>@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis/<your username>/long_read/7_rideogram/*txt .

## or if you have the zsh shell:
scp <your username>@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis/<your username>/long_read/7_rideogram/'*txt' .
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
We won't produce the .bam file in class, because it takes a little bit too long to run, but here are the steps you would follow:

Align K2 dogwood chromosome 9 to Cherokee Brave chromosome 9 with minimap2.
```
## Don't run this in class, it takes ~20 minutes to run with 3 cores, which is just a little too long for class
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -ax asm5 \
        --eqx \
        -o ChBrave_chr9-vs-K2_chr9.sam \
        -t 3 \
        hap1_subset_9.fa \
        K2_1.0.0_Hap1_Chr09.fasta \
        >& minimap2_output

## Convert SAM into BAM format

spack load /r67sol
samtools view -b -@ 1 ChBrave_chr9-vs-K2_chr9.sam > ChBrave_chr9-vs-K2_chr9.bam

## Delete the SAM file to save space

rm ChBrave_chr9-vs-K2_chr9.sam
```
Instead we'll just link the .bam file to our folders
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/8_syri_K2/ChBrave_chr9-vs-K2_chr9.bam .
```

Running SyRI on BAM file
```
conda activate syri_env

syri \
     -c ChBrave_chr9-vs-K2_chr9.bam \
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

plotsr --sr syri.out --genomes genomes.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300

conda deactivate
```
`scp` the png file to laptop to check out