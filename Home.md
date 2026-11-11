
# Karthikeyan Lab HPC Wiki 
## 1. Getting Started 
### Logging into HPC 
Using terminal (Mac) , CMD (Windows), or iTerm2: 
 
* Login with SSH: `ssh user@login.hpc.caltech.edu`
* Then type your Caltech password (you will not be able to see as you type)
* Open multiple SSH windows without re-entering password/multifactor authentication: [Caltech HPC Documentation](https://www.hpc.caltech.edu/documentation/faq/is-there-a-way-to-avoid-entering-my-password-in-new-ssh-windows) 

## 2. Essential Commands
[Essential Commands](Essential_Commands)

## 3. Connecting VS Code <--> HPC 
* On VS Code, install the extension "Remote"
* Once installed, Cmd-Shift-P
* Click "Remote-SSH: Connect to Host..." and enter Caltech HPC credentials
* The first time you log on, it'll take a few minutes

## 4. Requesting HPC Resources for a Jupyter Notebook
### Helpful for using Jupyter Notebooks to debug code on HPC CPUs/GPUs

* SSH into HPC on VS Code
* First-time: Need to make conda env visible to Jupyter notebooks [Caltech HPC Documentation](https://www.hpc.caltech.edu/documentation/software-and-modules/jupyter-notebook)
  > 'conda activate base'<br>
  > 'conda install ipykernel'<br>
  > 'python -m ipykernel install --user --name base --display-name "Python (base)"'<br>
  > 'conda activate my-new-env'<br>
  > 'conda install ipykernel'<br>
  > 'python -m ipykernel install --user --name my-new-env --display-name "Python (my-new-env)"'<br>

* Request GPU resources on HPC on terminal using 'srun'
  > 'srun --pty -t 00:40:00 -N 1 -p gpu --gres=gpu:p100:1 /bin/bash'<br>
  > Activate your desired conda env<br>
  > 'module load jupyter-ood/7.1.2'<br>
  > 'jupyter notebook --ip=0.0.0.0 --no-browser'<br>
  >  * copy the https starting with http://hpc-XX-XX.cm.cluster:8888<br>
  > Open the desired jupyter notebook on VS Code<br>
  > Select Kernel --> Existing Jupyter Server --> Paste URL --> Select "Python (conda-env)"<br>

* Ask Zahra if your have questions!

## 4. Folder Structure and Organization
Due to the migration of HPC groups from `/central` to `/resnick` the group will need to migrate from `/central/groups/enviromics` into `/resnick/groups/enviromics`.

In the process of moving hopefully we can reorganize the HPC. The current HPC group is quite disorganized and the goals of the reorganization are to **prevent data redundancy, streamline tool sharing, and keep the group organized.**

The overall organization will be split into 3 shared directories as well as an individual folder for each user. 

<pre>
/resnick/groups/enviromics/
│
├── tools/             # Shared software
├── database/          # Downloaded tool databases
├── data/              # Shared datasets
├── $USER/             # Personal space
</pre>

### Tools Folder 
There are lots of tools that we use as a group. These should be tools frequently used and especially those with a higher difficulty of installation. Tools and any changes might affect anyone using them thus any modification or additions will be discussed during lab meeting. Additionally, one should first install and test the tool in their own personal folder then if desired we can migrate it into the tools folder Located at `/central/groups/enviromics/tools`. 

Naming Conventions - TBD 
Update the [tools list](Tools) 

### Database Folder 
Lots of tools requiere the download of tool-specific databases. These tend to be quite large and take a long time to download. The purpose of the group is to prevent mutiple downloads of the same databases as well as tracking the version history. Located at `/central/groups/enviromics/database`. When any database is added or updated there are 2 steps to take:

Naming Conventions - TBD 
1. Update the [database list](Database) 
2. Set Read-Only permission 


### Data Folder 
Having sequencing data available to everyone should promote open source analysis and collaboration. The data folder can be used to store ones one sequencing data or data downloaded from outside sources. Once downloaded one should use symbolic links when working with data `ln -s /path/to/database ./`  Located at `/central/groups/enviromics/data`. When any data is added or updated there are 2 steps to take:

Naming Conventions - TBD 
1. Update the [data list](Data) 
2. Set Read-Only permission 

## 5. Job Submission 

[SLURM Commands](SLURM_Commands)

## 6. Modules and Enviroments 

[Modules and Environments](modules_conda)

## 7. Downloading sequences from Illumina basespace
The basespace cli tools is installed in enviromics/tool. To use it,
> First add the dir to your path: `export PATH="/resnick/groups/enviromics/tools:$PATH"`.
> Then login to your basespace account (where the fastq files were transferred) using `basespace auth`.
> List your projects `basespace list projects`.
> Download using the numeric project id:
```
basespace download project \
    -i PROJECT_ID \
    -o /output/dir
```



## 8. Text Processing 

[Text Processing ](text_processing)

## 9. Git Hub

[Git Hub ](git_hub)

## 10. To-Add
[To-Add ](To-Add)