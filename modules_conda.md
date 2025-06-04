`module avial` - list software 

`module load` - activate software
 
<details>
<summary>Useful Modules</summary>
hmmer 
</details>

### Conda Enviroments 
Everyone should have a conda installation either in their home direcotory or within `/resnick/groups/enviromics/$USER`. The installations should be miniconda (not anaconda, thats too big) or micromamba (prefered). 


<details>
<summary>Micromamba Install</summary>

[Micromamba wiki](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html)

Install Instructions: 

`"${SHELL}" <(curl -L micro.mamba.pm/install.sh)`
</details>

If using micromamba it is a good idea to add `alias conda='mamba` into .bashrc file

`conda create -n envname`   - create new conda enviroment 

`conda env create -f environment.yml` - export new conda enviroment 


### Singularity 

I havent not gotten any singluarity code to work lol. 