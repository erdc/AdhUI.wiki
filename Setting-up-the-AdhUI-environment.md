
### Prerequisites
This guide will help you get started by setting up all the prerequisite software for working with python and git repos.  
  
### Get git (https://git-scm.com/)

### Get conda for Python 3 (Miniconda https://conda.io/miniconda.html )
# 
# 
```
## Other useful things 
Things that you may need if working with private GitHub repos or an HPC. These are not necessarily   
required so you may just want to come back and add them later as needed.

### An updated Kerberos kit (https://centers.hpc.mil/users/index.html#overview)

### Set up SSH keys in on GitHub
SSH keys are the mechanism of authentication to GitHub. Once you set up your SSH key on your computer, and copy that key onto GitHub, you'll be able to authenticate without a username and password.  
1) Create a local ssh folder. The best way to do this is to use unix commands via GitBash since Windows will complain about the folder name. The folder should be in your personal directory (C:\Users\RDCHL***\.ssh).   
  a) Open gitBash in your C:\Users\RDCHL*** folder.  
  b) `mkdir .ssh`  
  c) `cd .ssh`  
2) Create a new SSH key via GitBash `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"` (https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)    
3) Load the SSH key into this GitBash instance (you'll need to do this every time you open GitBash)   
  a) `eval $(ssh-agent -s)`  
  b) `ssh-add ~/.ssh/id_rsa`  
4) Add the SSH key to GitHub. It will be available for all your projects on GitHub and you only need to do this once.   
  a) Click on your user image at the top of the GitHub page  
  b) Go to "Settings"  
  c) Go to "SSH and GPG Keys"  
  d) Open the public version of your SSH key on your machine in a text editor (will be something like id_rsa.pub)  
  e) Copy the entire file to the clipboard  
  f) On the GitHub page, click "New SSH key"  
  g) Paste the key and give it a title that you will understand (e.g. "desktop")  
```

## Creating the env
To install the package from conda:
`conda install -c erdc -c erdc/label/dev -c pyviz/label/dev -c conda-forge -c aquaveo adhui`  




