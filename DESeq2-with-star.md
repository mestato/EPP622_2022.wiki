### fix counts
We need counts files with only two columns and to remove the non-gene categories at the top
```
tail -n +5 EarlyBlommingRep1ReadsPerGene.out.tab | cut -f1,2 > EarlyBlommingRep1ReadsPerGene.out.fixed.tab
tail -n +5 EarlyBloomingRep2ReadsPerGene.out.tab | cut -f1,2 > EarlyBloomingRep2ReadsPerGene.out.fixed.tab
tail -n +5 LateBloomingRep1ReadsPerGene.out.tab | cut -f1,2 > LateBloomingRep1ReadsPerGene.out.fixed.tab
tail -n +5 LateBloomingRep2ReadsPerGene.out.tab | cut -f1,2 > LateBloomingRep2ReadsPerGene.out.fixed.tab
```
Alternative bash for loop...
```
for f in *Gene.out.tab
do
  outputfile=$(echo "$f" | sed 's/tab/fixed.tab/')
  echo "tail -n +5 $f | cut -f1,2 > $outputfile"
  tail -n +5 $f | cut -f1,2 > $outputfile
done
```

### scp
Open a terminal on your laptop and navigate to a folder where you can do the differential expression analysis. Get the counts and a gene annotation file
```
scp YOURUSERNAME@login.isaac.utk.edu:/lustre/isaac/proj/UTK0208/rnaseq/analysis/YOURUSERNAME/2_star/\*Gene.out.fixed.tab .
scp YOURUSERNAME@login.isaac.utk.edu:/lustre/isaac/proj/UTK0208/rnaseq/raw_data/Ppersica_298_v2.1.annotation_info.txt .
pwd
```

### R
