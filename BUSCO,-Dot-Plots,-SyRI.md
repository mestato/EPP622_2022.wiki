# BUSCO
BUSCO stands for Benchmarking Universal Single-Copy Orthologs. BUSCO is the tool used to measure completeness of the genome, transcriptome assemblies. Genes used for this assessment are selected from orthologous groups, present in 90% of the species as single-copy orthologs.

## Install BUSCO 
```
conda create -n busco -c conda-forge -c bioconda busco=5.3.2
conda activate busco
```
Lets Run BUSCO
```
ln -s ../Dogwood_hap1.fasta .
ln -s ../Dogwood_hap2.fasta .

busco -i Dogwood_hap1.fasta -m genome -l embryophyta -c 2 --out Dogwood_hap1.BUSCO
busco -i Dogwood_hap2.fasta -m genome -l embryophyta -c 2 --out Dogwood_hap2.BUSCO
```

## Dot Plot
D-Geneous is the online web tool to generate dot plot comparison between two genomes. Similarity, repetition, inversions and breaks can be assessed through the plot.
```
Input Files: Hap1 and Hap2 Fasta

D-Geneous can be accessed at: https://dgenies.toulouse.inra.fr/
``` 