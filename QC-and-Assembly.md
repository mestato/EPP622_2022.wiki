## Background

A cultivar of _Cornus florida_ 'Cherokee Brave' (a flowering dogwood) was sequenced with PacBio Hifi and Hi-C methods with the goal of assembling a high quality, haplotype resolved genome assembly.

Raw data is in the `/pickett_shared/teaching/EPP622_Fall2022/raw_data/Cherokee_Brave`

Make a new folder in your analysis directory called long_read

```
mkdir long_read
cd long_read
```

## QC

Always look at your raw data prior to doing anything with it! Hi-C is a form of Illumina sequencing, so fastqc can be used to assess those reads just like you did with the ant dataset. Lucky for us, the company that did the Hi-C sequencing for us sent along the fastqc report, so we don't have to run it. To assess Hifi data, we use a program called longqc, which we have directly install on sphinx. It is python based and requires a variety of dependencies. 

Setting up a conda environment with those dependencies installed best reproducible way to install the dependent packages and run the software again in the future. This allows you to just activate the environment and be able to use that software again. Creating individual environments for packages/softwares also ensures that there's no conflicting versions of dependencies. For more information on conda environments please see [this](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-with-commands).

First let's make a folder for our longqc analysis.
```
mkdir 1_longqc
cd 1_longqc
```

One way to set up a conda environment is with a .yml file. So let's set one up for longqc.

```
nano environment.yml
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
conda env create -f environment.yml 

conda activate longqc_env
```
Now we're ready to actually assess the quality of our data!

Symbolically link one of the PacBio runs.

```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/Cherokee_Brave/CherBrave_Run1_m64310e_211208_183918.fastq.gz .

python /sphinx_local/software/LongQC/longQC.py sampleqc \
    -x pb-hifi \
    -p 1 \
    -d \
    -o CherBr_Run1_output \
    CherBrave_Run1_m64310e_211208_183918.fastq.gz 





It takes a few minutes to create conda environments, so we'll run a little bit of code and then talk about the data and what we're doing while it's running.

```
conda create -n longqc -c bioconda longqc
```
