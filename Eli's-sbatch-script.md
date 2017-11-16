#!/bin/sh

#SBATCH --partition=gpu

#SBATCH --mem=60g

 

#Request a max of 52 CPUs

#SBATCH --cpus-per-task=56

 

#Request 4 GPUs

#SBATCH --gres=gpu:k80:4

 

#Change wall time to one week

#SBATCH --time=168:00:00

 
module load singularity/2.4
/path/to/keras python /path/to/train.py path/to/data.txt
