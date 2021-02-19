Henry re-summarized all this in a really pretty **Notion page**. [Check it out.](https://www.notion.so/PACE-ICE-GPU-for-Ez-CGP-8be7a2e57c6649229f36505d093952dd) 

# Helpful Links
The 'How-To' for Pace-Ice will likely change over time so refer to these links if the guide becomes out of date.
* "ICE Orientation" - [PDF Upload](https://drive.google.com/file/d/19xMz558dA9TUhWJadLnVYxTPqIbneiYF/view?usp=sharing) - [Original Source](https://pace.gatech.edu/sites/default/files/presentation_spring2020_0.pdf)
* PACE [Documentation](http://docs.pace.gatech.edu/) - for [conda envs](https://docs.pace.gatech.edu/software/anacondaEnv/) - for [pbs files](http://docs.pace.gatech.edu/scheduler/job_submission/) - for [misc commands](https://docs.pace.gatech.edu/gettingStarted/commands/) - for [file transfer](https://docs.pace.gatech.edu/storage/globus/)
* EMADE's [Guide to Using PACE-ICE](https://vip.gatech.edu/wiki/index.php/Guide_to_Using_PACE-ICE)
* Henry Hoa Luu's original notes - [Google Doc](https://docs.google.com/document/d/1fJ0ihQo8l7LGmRLYf76e0w3RjSXIYS6LtabKrxxrZNc/view)
* project-share folder on PACE-ICE: /storage/home/hpaceice1/shared-classes/materials/vip/AAD/ezcgp_subgroup

# Step-by-Step Guide
We'll try to summarize everything we have learned here in a, hopefully, easy guide.

## 1. SSH
Be sure to be on the Georgia Tech VPN before getting started.

### What does this mean?
Here is the dumbed down version of what 'ssh' is and does...We use the internet to 'ssh' from 'Computer A' to connect to 'Computer B', so that I can write commands from 'Computer A' and it will run and have access to files from 'Computer B'.

This means that I can carry around a $100 laptop, and as long as I have internet access, I can 'ssh' to my $2000+ desktop at home. Or it means I can 'ssh' into a massive network of computers provided by Georgia Tech to run large python scripts so I don't have to run it on my own computer!

### How To SSH
Replace 'someuser' with your Georgia Tech username

```ssh someuser@pace-ice.pace.gatech.edu```

If you have any issues connecting, contact Rodd and then we'll likely have to contact Dr. Jason Zutty.

## 2. Git
Go to our Wiki Page for [New VIP Students](https://github.com/ezCGP/ezCGP/wiki/New-VIP-Student-ToDo's) and follow the steps for the following:
* Clone Repository
* Edit .git/config
* Create + Add SSH Keys for both accounts

**NOTE** you will likely have to change your branch from 'master' to whichever you are working on with `git checkout <branchname>`.

Okay, now we should have the most recent set of code, and have the ability to push back up any changes we make locally.

## 3. Conda + Python Environments
Okay, 2 options here:
1. Create a symlink to the project-share folder where there is a conda folder for all of us to use
2. Create your own conda environment folder from scratch because...well I have no idea why you would do this

Symlink Option:
```
rm -rf ~/.conda                        #get rid of your old .conda folder
ln -s /storage/home/hpaceice1/shared-classes/materials/vip/AAD/ezcgp_subgroup/shared_conda ~/.conda
module avail anaconda                  #list all available versions
module load anaconda3/<YYYY.xx>        #replace <YYYY.xx> with the most recent version from the list to load it
conda activate ezcgp-py
```

From Scratch:
```
cd ~/                                  #go to your home directory
module avail anaconda                  #list all available versions
module load anaconda3/<YYYY.xx>        #replace <YYYY.xx> with the most recent version from the list to load it
cd ~/ezCGP/python_envs/
conda env create -f conda_environment.yml
conda install https://anaconda.org/anaconda/cudnn/7.6.5/download/linux-64/cudnn-7.6.5-cuda10.1_0.tar.bz2 #for tensorflow to work with gpu
conda activate ezcgp-py
```

## 4. Modify Outputs
We are going to delete the existing outputs folder and symlink it to data...just be sure not to add this change when you commit to your branch.
```
cd ~/ezCGP
rm -rf outputs
mkdir ~/data/ezcgp_outputs
ln -s /storage/home/hpaceice1/shared-classes/materials/vip/AAD/ezcgp_subgroup/outputs outputs
```


## 5. PBS
They use '.pbs' files to submit a 'job' to be run on an available computer (for simplicity's sake).

Here is a copy/paste from Henry's notes:

> -l: resource-list. One of the more important options, defines resources that the job requires. Examples are:
> * #PBS -l walltime=10:00:00 job requires 10 hours to run, will be stopped at 10 hours
> * #PBS -l nodes=2:ppn=4 job requires two nodes and 4 processors per node, for a total of 8 processors
> * #PBS -l mem=2gb job requires 2gb over all nodes
>
> -q: the queue the job is going to be submitted to. Ex:
> * #PBS -q force-6
>
> -N : job name (name that shows up in queue). Ex:
> * #PBS -N mpiScript
>
> -o : names output file. Ex:
> * #PBS -o results.out
>
> -j oe: combines output and error into one file. Ex:
> * #PBS -j oe
>
> -m <a,b,e>: email. Will send a status email based on any combination of a,b,e. b is when job begins, e is when job ends, and a is if job is aborted. Ex:
> * #PBS -m abe send an email for all three scenarios
>
> -M: email addresses to send status emails to. Ex:
> * #PBS -M user1@gatech.edu user2@gatech.edu will send emails to user1 and user2
>
> Example:
> ```
> #PBS -N exampleScript               # name of job
> #PBS -l nodes=1:ppn=2               # resources allocated, 1 node 2 processors
> #PBS -l walltime=15:00              # job will run at most 15 min
> #PBS -q force-6                     # job is submitted to force-6 queue
> #PBS -j oe                          # output and error is combined into the same file
> #PBS -o gettingStarted.out          # output file is named gettingStarted.out
>                                     # computation starts here
> cd $PBS_O_WORKDIR                   # changes into directory where script was submitted from
>
> echo "Started on `/bin/hostname`"   # prints name of compute node job was started on
> ```
>
> To request a specific core count:
> Add cores:x to the directive in your PBS script requesting nodes. Example:
> * #PBS -l nodes=1:ppn=1:cores24
> To reserve a job on specific nodes:
> 
> Add the -l nodes=<names> to the directives part of your PBS script. Example:
> * #PBS -l nodes=rich133-p32-33-l.pace.gatech.edu+rich133-p32-33-r.pace.gatech.edu would request 2 specific nodes.



## 6. Run
Go to where the pbs file is saved and run
```
qsub <filename>.pbs
```
If successful, the job ID will be printed to the terminal...will look something like ` 21558450.shared-sched.pace.gatech.edu`

Here are additional commands
```
qstat <jobid>             #ex qstat 21558450
qstat -u <username> -n    # check on all jobs you submitted
qdel <jobid>              # delete a job
```

[Other commands](https://docs.pace.gatech.edu/gettingStarted/commands/)

## 7. Testing Tensorflow GPU
Starting an interactive session with a GPU node:
``` qsub -I -q pace-ice-gpu -l nodes=1:ppn=8:gpus=1:exclusive_process ```

Load in required modules and run!
```
module load anaconda3/2020.02
module load cuda/10.1
conda activate ezcgp-py
python 
```

In the python3 REPL environment you can now verify:
```
import tensorflow as tf
print("Num GPUs Available: ", len(tf.config.experimental.list_physical_devices('GPU')))
```

## 8. MPI

TODO

I get this message after creating conda env...
> For Linux 64, Open MPI is built with CUDA awareness but this support is disabled by default.
> To enable it, please set the environmental variable OMPI_MCA_opal_cuda_support=true before
> launching your MPI processes. Equivalently, you can set the MCA parameter in the command line:
> mpiexec --mca opal_cuda_support 1 ...


## 9. Group Emails from PACE
The current settings in our submission scripts to PACE-ICE have it so that we receive emails when our jobs start and end. If you find that this adds way too much clutter to your inbox, I suggest you take 5min to do the following.

* Sign into [Outlook](mail.gatech.edu)
* In the top right, find the 'Settings' gear box icon; click it.
* At the bottom of that menu, find 'View all Outlook settings'; click it.
* Go to Mail->Rules; then click the '+' to add a new rule
* I suggest you call it 'PACE'
* In 'Add a condition', select 'From' in the dropdown menu and add the following address in the box
> adm@sched-pace-ice.pace.gatech.edu
> moabadmin@sched-pace-ice.pace.gatech.edu
* In 'Add an action', select 'Move to', and in the next box create and name a new folder, maybe call it 'PACE' as well
* Add another action; select 'Mark as read'
* And another optional action is to 'Categorize' the emails; create and name a new category/label
That should be it; click save and then all messages will be moved to a new folder and will be marked as read.

