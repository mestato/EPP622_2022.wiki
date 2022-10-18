## Background

Today we'll be comparing chromosome 9 of hap 1 of our _Cornus florida_ (flowering dogwood) genome to chromosome 9 of hap1 of my _Cornus kousa_ (kousa dogwood) using syri and _Nyssa sinensis_ (chinese tupelo) genome using RIdeogram.

## Install RStudio

Download [RStudio](https://www.rstudio.com/products/rstudio/download/). Scroll about halfway down the page to this section and follow the instructions:

<img width="1183" alt="Screen Shot 2022-10-17 at 7 31 28 PM" src="https://user-images.githubusercontent.com/59701737/196302526-0ae17898-1f92-4f21-9f47-e56987664496.png">

It should detect whether you're using mac or windows.

## Syri to compare flowering and kousa dogwood

Make a new directory in your `long_read` directory
```
mkdir 7_syri_kousa
cd 7_syri_kousa
```
Link files

```
ln -s /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/4_busco/hap1_subset_9.fa .
ln -s /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/7_syri_kousa/K2_1.0.0_Hap1_Chr09.fasta .

```
Align kousa dogwood chromosome 9 to flowering dogwood chromosome 9 with minimap2.
```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -ax asm5 \
        --eqx \
        -o florida_hap1-vs-kousa_hap1.sam \
        -t 2 \
        hap1_subset_9.fa \
        K2_1.0.0_Hap1_Chr09.fasta \
        >& minimap2_output
```
Convert SAM into BAM format
```
spack load /r67sol
samtools view -b -@ 1 florida_hap1-vs-kousa_hap1.sam > florida_hap1-vs-kousa_hap1.bam
```
Delete the SAM file to save space
```
rm florida_hap1-vs-kousa_hap1.sam
```
Running SyRI on BAM file
```
conda activate syri

syri \
     -c florida_hap1-vs-kousa_hap1.bam \
     -r hap1_subset_9.fa \
     -q K2_1.0.0_Hap1_Chr09.fasta \
     -F B --cigar --nc 3

conda deactivate
```
Copy the `genomes.txt` file to your directory.
```
cp /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/7_syri_kousa/genomes.txt .
```

Plot figure with plotsr
```
conda activate plotsr

plotsr --sr syri.out --genomes genomes.txt -o florida_hap1-vs-kousa_hap1_Chr9.png -H 8 -W 10 -d 300

conda deactivate
```

## Visualize _Nyssa sinensis_ vs. _Cornus florida_ 'Cherokee Brave' with RIdeogram

Make another directory in your `long_read` folder

```
mkdir 8_rideogram
cd 8_rideogram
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
scp <your username>:/