# Helpful Links
The 'How-To' for Pace-Ice will likely change over time so refer to these links if the guide becomes out of date.
* "ICE Orientation" - [PDF Upload](https://drive.google.com/file/d/19xMz558dA9TUhWJadLnVYxTPqIbneiYF/view?usp=sharing) - [Original Source](https://pace.gatech.edu/sites/default/files/presentation_spring2020_0.pdf)
* PACE [Documentation](http://docs.pace.gatech.edu/) - for [conda envs](https://docs.pace.gatech.edu/software/anacondaEnv/) - for [pbs files](http://docs.pace.gatech.edu/scheduler/job_submission/) - for [misc commands](https://docs.pace.gatech.edu/gettingStarted/commands/) - for [file transfer](https://docs.pace.gatech.edu/storage/globus/)
* EMADE's [Guide to Using PACE-ICE](https://vip.gatech.edu/wiki/index.php/Guide_to_Using_PACE-ICE)
* Henry Hoa Luu's original notes - [Google Doc](https://docs.google.com/document/d/1fJ0ihQo8l7LGmRLYf76e0w3RjSXIYS6LtabKrxxrZNc/view)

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

## 3. Conda
PACE-ICE has a very specific way they would like us to setup and use conda...our home directories have a 5gb limit but our '/data' folders have a higher limit so we want to 'hack' around to put our conda info in there.

```
cd ~/                                  #go to your home directory
mkdir ~/data/.conda                    #makes a hidden folder in the data directory
ln -s ~/data/.conda ~/.conda           #makes a symlink AKA symbolic link so that anything stored in ~/.conda actuall get's saved to ~/data/.conda
module avail anaconda                  #list all available versions
module load anaconda3/<YYYY.xx>        #replace <YYYY.xx> with the most recent version from the list to load it
conda create -n ezcgp-py --file conda_environment.yaml
conda activate ezcgp-py
pip install Augmentor
```

## 4. PBS
What we use pbs for


## 5. Run
Tings