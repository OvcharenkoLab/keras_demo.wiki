* Log into biowulf.nih.gov
* Execute the following statements to create a python virtualenv and then install the tensorflow with gpu library into it (only has to be done once for your account):
    * module load Anaconda
    * conda create --name tensorflow python=3.5
        1. note: you probably can use other versions of python if you wish.
    * source activate tensorflow
        1. note: turns on the python virtualenv.  reuse this statement in future logon session if you want to change or use the virtual env from the command line.
    *	conda install tensorflow-gpu
* Create a tensorflow program, say "test.py", and create a batch script test.sh to run it with the following commands:
    * #!/bin/bash
    * module load Anaconda
    * module load cuDNN/5.1/CUDA-8.0
    * source activate tensorflow
    * python test.py
* To run this program on the gpu partition, use
    * sbatch --partition=gpu --gres=gpu:k80:1 test.sh
        1. note that you can request different numbers of gpu and cpu cores with the arguments to sbatch described in https://hpc.nih.gov/docs/userguide.html#gpu
        2. also note that if you need to change where you store your python virtualenv (your home directory only has 8GB of space), follow the instructions at https://hpc.nih.gov/docs/python.html
