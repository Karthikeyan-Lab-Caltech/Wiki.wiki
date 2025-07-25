### Basic Commands 
`pwd` - print working directory 

`ls` - list files in directory 

`cd ..` - move directory back

`cd $directory` - move into directory 

`rm $file` - remove file

`mkdir $directory` - make directory

### File Operations 

`cp $file1 $file2` - copy file1 into file2 

`mv $file1 $file2` - rename file1 into file2

`sed 's/SEARCH/REPLACE/g' $file1 > $file2` - find and replace all occurrences of SEARCH with REPLACE

From computer (while not ssh into HPC)

`scp $file1 user@login.hpc.caltech.edu:/$file1` - Upload file1 from computer onto HPC 

### Permisions 
See permissions with `ls -l` 

<img src="https://github.com/user-attachments/assets/af3e984a-2f81-466c-93ec-3ebe510f5cdc" width ="500" > 

change permissions with 
`chmod ### $file `

For everything inside a directory 
`chmod -R ### $directory `

<details>
<summary>chmod numbers</summary>

|Number | Permision |
|------- | ------- | 
| 0 | --- | 
| 1 | --x | 
| 2 | -w- | 
| 3 | -wx | 
| 4 | r-- | 
| 5 | r-x | 
| 6 | rw- | 
| 7 | rwx | 


</details>

### Misc.

Count the number of folders in your current folder: `find * -maxdepth 0 -type d | wc -l`