Here we assume you are starting from a fresh slate and we'll take you step by step to have you ready to go in under 30 minutes.

# GitHub Accounts
If you're reading this, then you are on the 'github.com' ('public') servers; the emade organization and repository your worked out of your first semester in VIP is hosted on the 'github.gatech.edu' ('private') servers. You should have separate accounts and usernames for each; it is **important to note both usernames** and email them to rodd.talebi@gatech.edu and jason.zutty@gtri.gatech.edu so that you can be given write-access to each repository.

The intention of 2 repositories is that the private/gatech one is useful to Dr. Zutty to track your contributions for grading, and the public one is great to show future employers your work.

After you are added to ezCGP organization, you may wish to make your contributions to this repo visible on your github profile; follow [THESE](https://docs.github.com/en/github/setting-up-and-managing-your-github-user-account/publicizing-or-hiding-organization-membership) instructions to do that. The default is to remain private.

# Git Bash for Windows
Skip this if you are on any other OS.

Well, try to not to have Windows honestly...like just not great for programming. But if you must, make sure you have [Git Bash](https://www.stanleyulili.com/git/how-to-install-git-bash-on-windows/).

Rule of thumb: Use 'Anaconda Prompt' for all things python and conda; use 'Git Bash' for all things git; avoid the basic 'command' terminal in Windows.


# Clone Repository
Find and go to the directory/folder you'd like to be working out of. Run the following command which will create a folder called 'ezCGP' and will save all contents of the 'master' repo.
`git clone https://github.com/ezCGP/ezCGP.git`

# Edit .git/config
NOTE: '.git' folder is a 'hidden' directory because it starts with a '.', just trust me that it is there; in the terminal (Git Bash for Windows) in your ezCGP folder type `ls -a` to see it.

Inside your newly created repository, let's edit the .git/config file. What we want to do is add a second 'pushurl' under '[remote "origin"]' and should look something like this before you save.
```
[core]
    repositoryformatversion = 0
    ...
[remote "origin"]
    url = https://github.com/ezCGP/ezCGP.git
    fetch = +refs/heads/*:refs/remotes/origin/*
    pushurl = git@github.com:ezCGP/ezCGP.git
    pushurl = git@github.gatech.edu:emade/ezCGP.git
```
There may be other stuff in the config file but don't worry about it for now.

# Create + Add SSH Keys for both accounts
You may have already done this but it is important to revisit and make sure. Also I should note that the paths may be slightly different for Windows OS systems...sorry.

Go to `cd ~/.ssh` and `ls` for any 'id_rsa' files (again, use Git Bash here for Windows). There is a chance you won't have a .ssh folder; no big deal, just make one `mkdir ~/.ssh` and then `cd` to it. If you already have public/private keys for both your github.com and github.gatech.edu accounts, then you can skip most steps in the following guide; make sure you also have the config file.

I recommend saving your keys as 'id_rsa' for your github.com account and 'id_rsa_gatech' for your github.gatech.edu account.

Otherwise, to make (or even remake) keys for the 2 accounts, follow [this guide](https://medium.com/the-andela-way/a-practical-guide-to-managing-multiple-github-accounts-8e7970c8fd46); you can ignore the sections on making .gitconfig files. Here is a cheat sheet if you're too lazy to click the link:
```
$ cd ~/.ssh
$ ssh-keygen -t rsa -C "your_personal_email@domain.com" # save as id_rsa
$ ssh-keygen -t rsa -C "your_school_email@gatech.edu" # save as id_rsa_gatech
$ cat ~/.ssh/id_rsa.pub # copy, go to your github.com profile settings, and paste it as a 'New SSH key' 
$ cat ~/.ssh/id_rsa_gatech.pub # copy, go to your github.gatech.edu profile settings, and paste it as a 'New SSH key' 
```

Then note the following lines which will help establish permissions before you do any pushes to remote...so if git ever gets mad at you about permissions or authentication, just do the following:
```
$ eval `ssh-agent -s`
$ ssh-add ~/.ssh/id_rsa ~/.ssh/id_rsa_gatech
$ git push origin [BRANCHNAME]
```

Also you can only push 

# Download Dependencies + Set Up Python Environment

Check out the [MPI Help Page](https://github.com/ezCGP/ezCGP/wiki/MPI-Help) to download the relevant MPI software for your OS.

And when it comes to Python stuff, first I'm going to assume that you are using **Anaconda**/conda for your python. Do it.

Okay once you have Anaconda, we're going to create our own python environment to make sure that everyone has the exact same packages and versions. We also have to install *Augmentor* with pip because it is not yet in conda.

#### For Windows
This is going to be a different version of python than other OS...at the moment of writing this, TensorFlow is not offered on python 3.8.

Try the first line below normally; if it yells at you about 'mpi4py' not working, edit the requirements.txt file and comment out mpi4py by adding a hash in front of it so it looks like '#mpi4py', then save and close the txt file. Now retry the first line and then run the remaining 2 pip lines.
```
$ cd python_envs
$ conda create -n ezcgp-py python=3.7 -c conda-forge --file requirements.txt
$ conda activate ezcgp-py
$ pip install mpi4py
$ pip install Augmentor
$ pip install tensorflow-gpu==2.2.0
```

#### Other OS

```
$ cd python_envs
$ conda env create -f conda_environment.yml
```
...be sure to check out the *Conda Cheat Sheet* wiki for this repo.

And to activate/deactivate the environment...
```
$ conda activate ezcgp-py
$ conda deactivate
```

# Test Run
Just to make sure things are working let's try a basic 'problem'...
```
$ conda activate ezcgp-py
$ python main.py --help
$ python main.py -p problem_multiGaussian -n "my first run" -s 9 -t -d
$ ls outputs/problem_multiGaussian/
$ conda deactivate
```

# ZenHub
Consider adding ZenHub especially if you use Google Chrome for your web browser; we use ZenHub to better visualize our GitHub Issues and Tasks. Click [HERE](https://chrome.google.com/webstore/detail/zenhub-for-github/ogcgkffhplmphkaahpmffcafajaocjbd?hl=en-US) for the link to the Chrome web store.