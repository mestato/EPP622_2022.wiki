## Background

A cultivar of _Cornus florida_ 'Cherokee Brave' (a flowering dogwood) was sequenced with PacBio Hifi and Hi-C methods with the goal of assembling a high quality, haplotype resolved genome assembly. Here's an [intro slideshow](https://docs.google.com/presentation/d/1XssSIfJan_PgyaLmcvbBLXw-JBrfMx6gwRqaysUg6Uk/edit?usp=sharing).

## Installing conda

Before we can check out our data, we need to install and setup conda in order to run the needed software. Conda is an open source package and environment management system that can run on most operating systems (including our linux servers). It was originally designed for python, but can package and distribute software for any language. It can quickly install, run, and update packages and their dependencies. If a different version of python or a specific software is needed, conda can handle this as an environment management system as well. For more information, please check out [conda's website](https://docs.conda.io/en/latest/) or [this software carpentry lesson](https://carpentries-incubator.github.io/introduction-to-conda-for-data-scientists/).

We're just going to install miniconda.

Navigate back to your home directory. This can be done with just `cd` and you know you're in your home directory if `pwd` returns:
`/home/<your username>`

Once you're sure you're in your home directory run:

```
wget https://repo.anaconda.com/miniconda/Miniconda3-py39_4.12.0-Linux-x86_64.sh
``` 
Note: This will set up conda for you for any of our servers, but if you ever need to install it again, make sure there is not a more current version of miniconda. This can be checked [here](https://docs.conda.io/en/latest/miniconda.html#linux-installers). 

Then, run the script - 
```
## should be able to tab complete after typing Miniconda
bash Miniconda3-latest-Linux-x86_64.sh
```
Conda will be installed. You will have to log out and then log back in. Then, in order to correctly use Bioconda, run these commands (you have to run these just once) -
```bash
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

## QC with longqc and fastqc

Now that we have conda installed and configured, we can think about looking at our raw data. You should always look at your raw data prior to doing anything with it! We won't actually be running QC softwares due to thread constraints, but we'll still talk about them:) Hi-C is a form of Illumina sequencing, so fastqc can be used to assess those reads just like you did with the ant dataset. Lucky for us, the company that did the Hi-C sequencing for us sent along the fastqc report, so we don't have to run it. To assess Hifi data, we use a program called longqc, which we have directly installed on sphinx. It is python based and requires a variety of dependencies. 

Setting up a conda environment with those dependencies installed best reproducible way to get the dependent packages we need and run the software again in the future. This allows you to just activate the environment and be able to use that software again. Creating individual environments for packages/softwares also ensures that there's no conflicting versions of dependencies. For more information on conda environments please see [this](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-with-commands) or the [working with environments](https://carpentries-incubator.github.io/introduction-to-conda-for-data-scientists/02-working-with-environments/index.html) portion of the software carpentry lesson.

Make a new folder in your analysis directory called long_read. 
```
mkdir long_read
cd long_read
```

And within the long_read folder let's make a folder for our longqc analysis.
```
mkdir 1_longqc
cd 1_longqc
```

### Setting up a conda environment

One way to set up a conda environment is with a .yml file. So let's set one up for longqc.

```
nano longqc_env.yml
```

Paste this into the file:
```
name: longqc_env

channels:
- bioconda

dependencies:
- numpy=1.21
- scipy=1.7
- matplotlib=3.5
- scikit-learn=1.0
- pandas=1.3
- jinja2=3.0
- h5py=3.6
- pysam=0.15
- edlib=1.2
- python-edlib=1.3
```
Save and quit.

Now to actually create and activate the environment:

```
conda env create -f longqc_env.yml

conda activate longqc_env
```
You can tell that it was installed properly by just calling the software:
```
python /sphinx_local/software/LongQC/longQC.py --help
```
Now we would be ready to actually assess the quality of our data! But unfortunately longqc requires at least 4 cores to run, so we won't be able to run it during class. If you were to run longQC here's an example of what it could look like:

These are the names of my PacBio data files:

<img width="425" alt="Screen Shot 2022-10-04 at 10 12 04 AM" src="https://user-images.githubusercontent.com/59701737/193843038-33abe6c3-b5bb-4486-80df-a00ed9e9bb95.png">

Because each file takes a while for longqc to work through, it's easier to go through the files with a for loop like below.
```
## don't actually do for class; this is just an example
## you would symbolically link all of your fastq.gz files
for f in *.fastq.gz
do
    python /sphinx_local/software/LongQC/longQC.py sampleqc \
    -x pb-hifi \
    -p 15 \
    -d \ 
    -o ${f%%_m*}_output \ 
    $f 
done
```
* `-x` selects which mode you want to run it in. pb-hifi isn't an option in their actual documentation, but if you look at the actual python script it is.
* `-p` number of threads
* `-d` makes minimap run in parallel; speeds up process
* `-o` name of output folder to generate and put results in and can't already exist in directory; The {f%%_m*} part of the for loop strips everything after _m from the file name to make the folders CherBrave_Run1, CherBrave_Run2, and CherBrave_Run3.
* `input file` name of file (can be a .bam or .fastq) to run longqc on

### Copying QC to Desktop

Instead let's just copy the output web summaries of longqc and fastqc to our laptops to look at them.

```
## navigate to where you want to save the QC reports on your laptop
scp <your username>@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/1_longqc/*html .
```
If you are you using a mac with zsh shell, this will probably throw an error about no matches being found, if that's the case you can just wrap *html in quotes like this:
```
scp <your username>@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/1_longqc/'*html' .
```

## Assembly

We use Hifiasm for genome assembly, which incorporates HiFi and Hi-C data to generate an assembly. For more information see their [documentation](https://hifiasm.readthedocs.io/en/latest/), [github](https://github.com/chhylp123/hifiasm), or [publication](https://www.nature.com/articles/s41592-020-01056-5). Output is a haplotype resolved assembly (i.e. you'll have two separate files for the contiguous haplotype 1 and 2). We don't have enough cores for everyone to run this either, but here's an example of what you could run if you were assembling your own genome.

```
## Just an example; don't run this for class
## Open up a screen session and run:
<location of hifiasm>/hifiasm \
	-o Cornus_florida_CherokeeBrave_v.3.0.0 \
	-t 40 \
	--hg-size 1541m \
	--h1 CherBrave_sp22227_S3HiC_R1.fastq.gz \
	--h2 CherBrave_sp22227_S3HiC_R2.fastq.gz \
	CherBrave_Run1_m64310e_211208_183918.fastq.gz \
	CherBrave_Run2_m54334Ue_211217_062947.fastq.gz \
	CherBrave_Run3_m54334Ue_220211_075016.fastq.gz \
	>& hifiasm_output.txt
```
* `-o` prefix for output files
* `-t` number of threads
* `--hg-size` estimated size of haploid genome
* `--h1` Hi-C forward reads
* `--h2` Hi-C reverse reads
* `input` PacBio Hifi reads (CherBrave_Run1-3)
* `>&` writes the standard output to hifiasm_output.txt

Check out [this documentation](https://hifiasm.readthedocs.io/en/latest/interpreting-output.html) for more information on the output files. Note it will output .gfa files, which are assembly graphs and will need to be converted to fasta files. This could be done by:
```
## example; don't do in class
# convert gfa to fasta - primary haplotype
awk '/^S/{print ">"$2;print $3}' \
Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg.gfa \ # gfa file you want to convert
> Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg.fasta # name you want the fasta file to be
```

## Stats on assembly 

### Hifiasm Assembly
Make a new folder in your long_read folder called 2_hifiasm.
`pwd` should output `/pickett_shared/teaching/EPP622_Fall2022/analysis/<your name>/long_read`
```
mkdir 2_hifiasm
cd 2_hifiasm
```
Hap 1 & 2 are located here: `/pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/2_hifiasm`

Symbolically link hap 1 & 2 (the outputs from hifiasm)
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/2_hifiasm/*fasta .
```

Load java
```
spack load /wgx2dcw
```
Run bbmap and store the output in a .txt file (only uses 1 thread, so we should be good)
```
/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg.fasta \
> Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg.stats.txt

/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg.fasta \
> Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg.stats.txt
```
Let's take a look at the top part of the files
```
head -15 Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg.stats.txt
head -15 Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg.stats.txt
```
### 3D-DNA Assembly

As long as we have time, let's check out the scaffolded/chromosome level assembly. The chromosome level assembly was produced using Juicer and 3D-DNA. For more information about their pipeline and how to run it please see their [cookbook](https://aidenlab.org/assembly/manual_180322.pdf). There's lots of code involved, so if you are ever using their pipeline and need help, feel free to reach out, but I won't put all the code here.

Let's just check out how the final 3D-DNA assembly compares to the hifiasm assembly

The 3D-DNA assembly is here `/pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/3_3d-dna`

Let's make a new folder and symbolically link the 3D-DNA hap 1 & 2 files!
```
cd ../
pwd
# should output /pickett_shared/teaching/EPP622_Fall2022/analysis/<your folder name>/long_read
mkdir 3_3d-dna
cd 3_3d-dna
ln -s /pickett_shared/teaching/EPP622_Fall2022/long_read/analysis/3_3d-dna/*fasta .
```
Now run bbmap again
```
# java should already be loaded, so you don't need to load it again
/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg_HiC.fasta \
> Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg_HiC.stats.txt

/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg_HiC.fasta \
> Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg_HiC.stats.txt
```
Let's take a look at the top part of the files again
```
head -15 Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap1.p_ctg_HiC.stats.txt
head -15 Cornus_florida_CherokeeBrave_v.3.0.0.hic.hap2.p_ctg_HiC.stats.txt
```