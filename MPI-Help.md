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
returns an integer to represent the core number identity
* 0 is the 'main' core
* value goes as high as [number of cores]-1
'''

node_size = MPI.COMM_WORLD.Get_size()
'''
returns the number of cores used for the python process.
if mpiexec is not called with python, then it returns 1
'''

if node_rank == 0:
    # do things we only want the 'main'/'task manager' core to handle
    pass

MPI.COMM_WORLD.Barrier()
'''
as a way to sync-up all the processes, this barrier waits for all the 
individual cores to reach that line of code before they are all allowed to continue
'''

many_items = MPI.COMM_WORLD.gather(item, root=0)
# combines the values stored in `item` for each core and makes it available to the 'main'/'task manager' core 0.

item = MPI.COMM_WORLD.scatter(many_items, root=0)
# distributes the value stored in `many_items` for core 0, to the variable `item` for all the other cores (including core 0)
```

# Run Python with mpiexec

The code should still work but only on 1 core if not running with mpiexec.

But when we do want to parallelize, we can run python with `mpiexec -n [#] python [pythonfile.py]`

Here is a [reference page](https://docs.par-tec.com/html/psmpi-userguide/rn01re01.html)

There are also these PATH variables that you can set for your run that I got from previous semester students:
* `OMP_NUM_THREADS=1` [stackoverflow thread](https://stackoverflow.com/questions/43894608/use-of-omp-num-threads-1-for-python-multiprocessing)
* `KMP_WARNING=OFF` ...can't find anything on this
* `OMP_PROC_BIND=FALSE` ...also can't say what this does

All together...
```
OMP_NUM_THREADS=1 KMP_WARNING=OFF OMP_PROC_BIND=FALSE mpiexec -n [#] python [pythonfile.py]
```

# GPU or Machine MultiProcessing?
Well, the goal is to eventually move to distribute our evaluation over multiple machines on the cloud. We can do that potentially by reserving nodes each with a cpu and gpu, noting their IP addresses, and adding them to a hostfile. Just an idea; more on that:
* [YouTube example](https://www.youtube.com/watch?v=3F7P2lAD6hw&feature=youtu.be&t=594)
* [StackOverflow](https://stackoverflow.com/questions/40595494/how-i-can-create-a-hostfile-using-mpi)
* [PACE (not PACE ICE) Doc](https://docs.pace.gatech.edu/software/mpi_guide/)