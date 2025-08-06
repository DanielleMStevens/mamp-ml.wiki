# Welcome to the mamp-ml wiki!

This wiki currently contains troubleshooting advice if you run into any issues install mamp-ml and its many dependencies. Keep in mind this is not a comprehensive list and so if you run into an issue that can not be solved, **please feel free to submit an issue** and provide as much documentation as you can:

Useful information can include: 
* what computer/operating system are you running on
* if you have a GPU available and if so, what mode
* are you using an HPC
* Output of the error

## Guide to installing conda locally

If you have yet to install conda and are working on your own machine (not HPC), please use the directions below to help with install.

```
# go to this website https://www.anaconda.com/distribution/
# select the 3rd distribution if you don't already use anaconda 
# my computer is a linux, so I have downloaded the linux distribution 
# and can use bash to intall it
bash Anaconda-latest-Linux-x86_64.sh

# run so your computer can find conda with your path
# for anaconda 2 :
export PATH=~/anaconda2/bin:$PATH

# for anaconda 3 :
export PATH=~/anaconda3/bin:$PATH

# if you need to initalize conda
conda init 
source ~/.bashrc
```

## Potential modifications for HPC users
Due to a combination of permission and security limitations, you may not be able to install mamp-ml directly using the install script. This is, in part, many HPCs have some software already available that you don't need to install. If this is you, please try installing manually rather than running the install_script with the following commands: 

```
# if your HPC uses module to install software, please use that to activate conda
module load anaconda3

```


```
