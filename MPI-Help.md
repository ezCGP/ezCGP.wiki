# What is MPI?
* [Wikipedia](https://en.wikipedia.org/wiki/Message_Passing_Interface)
* [Some guy's tutorial](https://mpitutorial.com/tutorials/mpi-introduction/)

MPI -> Message Passing Interface:
Basically a 'basic'/'low-level' way to get individual CPU cores to communicate with each other. So we need to download some software so that our computer can perform MPI, and then we need a python package + sprinkle in a few lines of code in our py scripts to be able to leverage the MPI software.

# Download MPI Software

## Windows
[MS-MPI](https://docs.microsoft.com/en-us/message-passing-interface/microsoft-mpi?redirectedfrom=MSDN)

## Mac
`brew install mpich` TODO verify

## Linux
`sudo apt install mpich`