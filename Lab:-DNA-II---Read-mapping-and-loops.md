# BWA (Burrows-Wheeler Alignment)
In today's lab, we will be mapping our reads to the _Solenopsis_ reference genome using [bwa](http://bio-bwa.sourceforge.net/). Before we get started, let's prep our directories and retrieve the reference genome index files.

First, change into your personal directory and make a new directory titled `4_bwa`. As a reminder, the path to your personal working directory should be `/pickett_shared/teaching/EPP622_Fall2022/analysis/<your_utk_username>`. Then, create a new directory called `4_bwa` and change into it.

```
mkdir 4_bwa
cd 4_bwa
```

The next step of this process is to download the reference genome and index it. In the interest of time, we already downloaded and indexed the genome for you. The necessary files can be found here: `/pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome`. However, if you need to index a reference genome for your project, the command is:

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

In this lab, you are running each program on a single file. In reality, you will have dozens of files, and typing out the command for each file is tedious and cumbersome. Instead, we can adapt our code to iterate through all our files with a few modifications. 

The first thing we need to do is extract the basename from each of the files. We can do this using `sed`; also known as "stream editor", `sed` is incredibly powerful, as it can be used to replace, search, insert, or delete items in a file.  

**NOTE**: although these scripts use `bwa`, you can adapt these scripts to any program you want to run.

```
for file in *-trimmed.fastq
do
    basename=$(echo "$file" | sed 's/-trimmed.fastq//')
    echo $file
    echo $basename
done
```

The `sed 's/_1.fastq//'` part of the command substitutes (the "s") the "-trimmed.fastq" part of the filename with nothing (notice the emptiness between the slashes). So if I were to run this script on my assigned file (instructor is SRR6922470, yours will be different), my results would be:

```
SRR6922470_1-trimmed.fastq
SRR6922470_1
```

Now, let's combine this new code with our old `bwa` code. Note that the only thing that changes is the first part of the input and output files will be ${basename} instead of the file's name hardcoded in our previous example.

```
for file in *-trimmed.fastq
do
    basename=$(echo "$file" | sed 's/-trimmed.fastq//')
    echo $basename

    bwa mem -t 6 \
    solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
    ${basename}-trimmed.fastq \
    | samtools view -bh \
    | samtools sort \
    -@ 6 \
    -o ${basename}_sorted.bam

done
```

This above code works great if you have single-end reads, but what about paired-end? You can use `sed` on the forward read (_1) to get the read accession ID only (SRR###) and then hardcode in "_1" and "_2" for the forward and reverse reads, respectively. Let's see an example:

```
for file in *_1-trimmed.fastq
do
    basename=$(echo "$file" | sed 's/_1-trimmed.fastq//') 
    echo $basename #you will get SRR### instead of SRR###_1 like in the previous example

    bwa mem -t 6 \
    solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
    ${basename}_1-trimmed.fastq \ #hardcode in "_1" 
    ${basename}_2-trimmed.fastq \ #hardcode in "_2" 
    | samtools view -bh \
    | samtools sort \
    -@ 6 \
    -o ${basename}_sorted.bam

done
```

As a note, the above command won't execute with our current setup because we are working with single-end data, but hopefully, this guide will help any future analysis you may have where you have to run many files through a program. 