# What is MPI?
* [Wikipedia](https://en.wikipedia.org/wiki/Message_Passing_Interface)
* [Some guy's tutorial](https://mpitutorial.com/tutorials/mpi-introduction/)

MPI -> Message Passing Interface:
Basically a 'basic'/'low-level' way to get individual CPU cores to communicate with each other. So we need to download some software so that our computer can perform MPI, and then we need a python package + sprinkle in a few lines of code in our py scripts to be able to leverage the MPI software. On Windows, [try this](https://docs.alfresco.com/4.2/tasks/fot-addpath.html) to add to your Path.

# Download MPI Software

These each should have install mpiexec somewhere on your machine. After download on Mac and Linux, it should already be in your `$PATH`; if you run `which mpiexec` and it returns with a file path location then you're all set.

## Windows
MS-MPI [Documentation](https://docs.microsoft.com/en-us/message-passing-interface/microsoft-mpi?redirectedfrom=MSDN) page and [v10.1.2 Download](https://www.microsoft.com/en-us/download/confirmation.aspx?id=100593) Link.

Should be saved to `C:\Program Files\Microsoft MPI\Bin\mpiexec`

## Mac
`brew install mpich` assuming you have homebrew already installed

## Linux
`sudo apt install mpich`


# Python Package
We'll be using the MPI module in [mpi4py](https://mpi4py.readthedocs.io/en/stable/). Install with `pip install mpi4py` or `conda install mpi4py`.

Note, you can't import mpi4py and then later call MPI; treat MPI as the module itself like with matplotlib.pyplot...`from mpi4py import MPI` is the accepted way to import.

## Quick Usage Overview
```
from mpi4py import MPI

node_rank = MPI.COMM_WORLD.Get_rank()
'''
returns an integer to represent the core number identity0 is the 'main' core
'''

```


