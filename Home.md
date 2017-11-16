Welcome to the keras_demo wiki!!!

1) Create Singularity image using singularity-hub.org using this repository's Singularity file

2) Download image to biowulf, in /data/USERNAME: 

    `sinteractive --mem=60g --cpus-per-task=36 --gres=gpu:k80:4`

    `module load singularity/2.4`

    `singularity pull shub://OvcharenkoLab/Singularity`

3) Run image on biowulf:

python: `./keras python /path/to/file.py #Can be in /data, must make sure it's mapped to singularity`

ipython `./keras ipython`

Jupyter notebook: `./keras notebook`
