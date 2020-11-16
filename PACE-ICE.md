# Helpful Links
The 'How-To' for Pace-Ice will likely change over time so refer to these links if the guide becomes out of date.
* "ICE Orientation" - [PDF Upload](https://drive.google.com/file/d/19xMz558dA9TUhWJadLnVYxTPqIbneiYF/view?usp=sharing) - [Original Source](https://pace.gatech.edu/sites/default/files/presentation_spring2020_0.pdf)
* PACE [Documentation](http://docs.pace.gatech.edu/) - for [conda envs](https://docs.pace.gatech.edu/software/anacondaEnv/) - for [pbs files](http://docs.pace.gatech.edu/scheduler/job_submission/)
* Henry Hoa Luu's original notes - [Google Doc](https://docs.google.com/document/d/1fJ0ihQo8l7LGmRLYf76e0w3RjSXIYS6LtabKrxxrZNc/view)

# Step-by-Step Guide
We'll try to summarize everything we have learned here in a, hopefully, easy guide.

## SSH
Be sure to be on the Georgia Tech VPN before getting started.

### What does this mean?
Here is the dumbed down version of what 'ssh' is and does...We use the internet to 'ssh' from 'Computer A' to connect to 'Computer B', so that I can write commands from 'Computer A' and it will run and have access to files from 'Computer B'.

This means that I can carry around a $100 laptop, and as long as I have internet access, I can 'ssh' to my $2000+ desktop at home. Or it means I can 'ssh' into a massive network of computers provided by Georgia Tech to run large python scripts so I don't have to run it on my own computer!

### How To SSH
Replace 'someuser' with your Georgia Tech username
`ssh someuser@pace-ice.pace.gatech.edu`

If you have any issues connecting, contact Rodd and then we'll likely have to contact Dr. Jason Zutty.