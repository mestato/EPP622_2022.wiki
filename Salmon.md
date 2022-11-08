## More squeue
We can look at all the jobs competing for our resources for the class (you can do this for any partition)
```
squeue -p condo-epp622
```

## Salmon indexing
Indexing the transcriptome. A bit more complicated than we are used to. let's follow the instructions to use the entire genome as a decoy...

Concatenating the genome to the end of the transcriptome you want to index
```
cat Ppersica_298_v2.1.transcript.fa Ppersica_298_v2.0.fa > Ppersica_298_v2.1.transcript.DECOY.fa
```
Populating the decoys.txt file with the chromosome names.
```
grep '^>' Ppersica_298_v2.0.fa | sed 's/>//' > decoys.txt
```

Get info on how to index
```
/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon index -h
```

Write our script and submit.
```
#!/bin/bash
#SBATCH -J index
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 01:00:00
#SBATCH --mem-per-cpu=16G

time /lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
        index \
        -t Ppersica_298_v2.1.transcript.DECOY.fa \
        -i salmon_transcripts_index \
        --decoys decoys.txt \
        -k 31
```

## Quasi mapping

Go to your analysis directory and set up a 3_salmon folder.

```
ln -s /lustre/isaac/proj/UTK0208/rnaseq/raw_data/*fastq.gz .
```
Script to quasi map
```
#!/bin/bash
#SBATCH -J salmon
#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 00:20:00
#SBATCH --mem-per-cpu=4G

time \
/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
quant \
-i ../../../raw_data/salmon_transcripts_index \
-l IU \
-1 EarlyBlommingRep1_1.fastq.gz \
-2 EarlyBlommingRep1_2.fastq.gz \
--validateMappings \
-o EarlyBlommingRep1_quant \
--threads 4
```

Batch array. We'll use the same filenames script.
```
cp ../2_star/filenames.txt .
```

Carefully construct script:
```
#!/bin/bash
#SBATCH -J salmonTA
#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 00:20:00
#SBATCH --mem-per-cpu=4G
#SBATCH --array=1-3

readonefile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
echo "readonefile is $readonefile"
readtwofile=$(echo $readonefile | sed 's/_1.fastq.gz/_2.fastq.gz/')
echo "readtwofile is $readtwofile"
quantdir=$(echo $readonefile | sed 's/_1.fastq.gz/_quant/')
echo "quantdir is $quantdir"

time \
/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
quant \
-i ../../../raw_data/salmon_transcripts_index \
-l IU \
-1 $readonefile \
-2 $readtwofile \
--validateMappings \
-o $quantdir \
--threads 4
```
And run with sbatch

## Salmon vs STAR

Lets compare our read mapping rates from within the 3_salmon directory
```
grep 'Mapping rate' slurm*
grep 'Uniquely mapped reads %' ../2_star/*Log.final.out
```

Lets compare our ambiguous read count
```
```

Lets compare the itme taken to map
```
grep "^real" slurm*
grep "^real" ../2_star/slurm*
```

For future reference the time command outputs three measures of time:
* real or total or elapsed (wall clock time) is the time from start to finish of the call. It is the time from the moment you hit the Enter key until the moment the command is completed.
* user - amount of CPU time spent in user mode.
* system or sys - amount of CPU time spent in kernel mode.