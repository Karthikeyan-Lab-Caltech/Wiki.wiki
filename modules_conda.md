### Conda Enviroments 
Everyone should have a conda installation either in their home direcotory or within `/resnick/groups/enviromics/$USER`. The installations should be miniconda (not anaconda, thats too big) or micromamba (prefered). 

<details>
<summary>Micromamba Install</summary>

[Micromamba wiki](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html)

Install Instructions: 
`"${SHELL}" <(curl -L micro.mamba.pm/install.sh)`

If using micromamba it is a good idea to add `alias conda='mamba` into .bashrc file

</details>


There is a group micromamba installation located at `/resnick/groups/enviromics/tools/micromamba`
There are 2 important consideration when installing and using micromamba. 
**The binary**  - this is the program file that runs all the mamba commands. Importantly- this does not store the environments but does known how to manage them. This is stored at `/resnick/../micromamba/bin/micromamba`. 
**MAMBA_ROOT_PREFIX** - this is the enviromental variable that tells micromamba where the environments are stored. The default will be your personal installation but can be used to point to shared envs. 

These two are independent of each other. Ideally you would use youre personal micromamba binary and just alter MAMBA_ROOT_PREFIX to point to the shared groups. When you installed your personal micromamba it will be set as a default and therefore to use shared envs one will only need to change MAMBA_ROOT_PREFIX to use shared envs. 

I would recommend added these commands to your .bashrc in order to quickly switch between shared and private envs. 

`alias usegroup='export MAMBA_ROOT_PREFIX='/resnick/groups/enviromics/tools/micromamba''`

`alias useprivate='export MAMBA_ROOT_PREFIX='/resnick/groups/enviromics/sal/micromamba''`


### Basic Conda Commands 

`conda create -n envname`   - create new conda enviroment 

`conda env create -f environment.yml` - export new conda enviroment 

### Basic Module Commands 

module avial` - list software 

`module load` - activate software
 
<details>
<summary>Useful Modules</summary>
hmmer 
</details>


### Singularity 

I havent not gotten any singluarity code to work lol. 