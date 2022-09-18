# BWA (Burrows-Wheeler Alignment)
In today's lab, we will be mapping our reads to the _Solenopsis_ reference genome using [bwa](http://bio-bwa.sourceforge.net/). Before we get started, let's prep our directories and retrieve the reference genome index files.

First, change into your personal directory and make a new directory titled `4_bwa`. As a reminder, the path to your personal working directory should be `/pickett_shared/teaching/EPP622_Fall2022/analysis/<your_utk_username>`. Then, create a new directory called `4_bwa` and change into it.
```
mkdir 4_bwa
cd 4_bwa

```

The next step of this process is to download the reference genome and index it. A genome index is very similar to the index seen in books in that it aids the aligner in narrowing down a specific region of origin for each query sequence. In the interest of time, we already downloaded and indexed the genome for you. The necessary files can be found here: `/pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome`. However, if you need to index a reference genome for your project, the command is:

```
#for your reference, do not perform for this lab!
bwa index <your_organism_ref_genome.fasta>
```

Let's copy the _Solenopsis_ genome and index files to our working directories for easier access. First, create a new directory within your `4_bwa` directory (called `solenopsis_genome_index` and then symbolically link all the necessary files.

```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../../../../raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta* .
```
Next, change back into your `4_bwa` directory (`cd ../`) and symbolically link your trimmed fastq file.

```
cd ../
ln -s ../3_skewer/<your_assigned_read_set>-trimmed.fastq .
```

Now, we are almost ready! Load `bwa` and `samtools` using `spack`. The output of your `bwa` run is a SAM file and we will need to convert it to a BAM file. Using the fancy `|` notation we learned in the Software Carpentry lessons, we can combine these commands to save time.

```
spack load bwa
spack load samtools@1.9%gcc@8.4.1

bwa mem -t 6 \ #-t is used to specify the number of threads to run the job (bwa)
solenopsis_genome_index/UNIL_Sinv_3.0.fasta \ #the reference genome
<your_assigned_read_set>-trimmed.fastq \
| samtools view -bh \ #view is used to convert files, -bh converts the file to BAM (binary) with a header
| samtools sort \ #sorts the BAM file
-@ 6 \ #number of threads to run the job (samtools)
-o <your_assigned_read_set>_sorted.bam #the outfile 
```
Once the command stops running, you can extract stats from your sorted.bam file using `samtools flagstat` and output to a separate file.

```
samtools flagstat <your_assigned_read_set>_sorted.bam > <your_assigned_read_set>_sorted.stats
```

Open up your sorted.stats file using `cat` to view various statistics. You may notice the % of reads mapped, and this value may be very high (>99% reads mapped). While this statistic does correctly report the number of reads mapped, the percentage is wrong because `bwa` only counts reads that map to the reference as input reads. 

To rectify this, we can use the `bc` calculator tool to calculate the total number of reads from our assigned fastq file, and use this as the denominator to calculate the correct % for mapped reads.

```
spack load bc%gcc@8.4.1
echo $(cat <your_assigned_read_set>-trimmed.fastq | wc -l)/4 | bc
```
% reads mapped = (total # of reads mapped from flagstat)/(total number of reads from bc command) * 100

# Add Read Groups (?)

# For your reference - Using loops to run `bwa` (or any program) on multiple files.

  