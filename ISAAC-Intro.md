Notes
* You should never run jobs on the login node! It is only to set up your scripts to launch your jobs through the scheduler.
* Keep the [documentation](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/system-overview-cluster-at-kpb/) handy!
* The [user portal](https://portal.acf.tennessee.edu/) will enable you to see what projects you are a part of and where you can store data and how much
* You should be a part of ACF-UTK0138(Fall 2020: EPP 622: Bioinformatics Applications) and see storage at /lustre/isaac/proj/UTK0138
* Your default 


Log into Isaac Next Gen. After your password, it will send you a Duo push.
```
ssh <yourusername>@login.isaac.utk.edu
```

The software system is just like spack, only the command is "module". (Its actually spack but the command module is what is used in the documentation). Lets see what is available.
```
module avail
```
BWA is something we have used before, let's see whats going on with that
```
spack load bwa
bwa
```

Go to the project directory
```
/lustre/isaac/proj/UTK0032/
```
You will see a directory set up for our practice. cd into it and create a directory for your lab
```
cd isaac_practice
mkdir <yourusername>
cd <yourusername>
```

I've already downloaded our old solenopsis data, the genome, and indexed the genome with bwa. 

### Simple example - single command.
By default, SLURM scheduler assumes the working directory to be the directory from which the jobs are being submitted.

Run bwa on one file. Create this script.
```
```


