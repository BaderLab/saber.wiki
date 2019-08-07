This document presents step-by-step instructions for installing and training Saber on various compute clusters.

## Compute Canada

These instructions will be written for the [Béluga](https://docs.computecanada.ca/wiki/B%C3%A9luga/en) cluster in particular, but usage across all Compute Canada (CC) clusters should be nearly identical.

### Installation

Start by SSH'ing into a login node, e.g.

```sh
$ ssh <username>@beluga.computecanada.ca
```

Then clone the repo to your `PROJECT` folder

```sh
# "def-someuser" will be the group you belong to
$ PROJECT_DIR = ~/projects/<def-someuser>/<username>
$ cd $PROJECT_DIR
$ git clone https://github.com/BaderLab/saber.git
$ cd saber
```

Next, we will create an environment and install the package and all its dependencies. Note, you only need to do this _once_.

```sh
# Path to where the environment will be created
$ ENV_DIR=~/saber

# Create a virtual environment
$ module load python/3.7 cuda/10.0
$ virtualenv --no-download --python=python3.7 $ENV
$ source $ENV/bin/activate
(saber) $ pip install --upgrade pip

# Packages available in the CC wheelhouse
(saber) $ pip install scikit-learn torch pytorch_transformers Keras-Preprocessing spacy nltk neuralcoref --no-index

# Install the nightly build of PyTorch (TEMPORARY)
(saber) $ pip install torch_nightly -f https://download.pytorch.org/whl/nightly/cu100/torch_nightly.html

# Install Saber
(saber) $ git checkout development
(saber) $ pip install -e .

# Install seqeval fork (TEMPORARY)
(saber) $ git clone https://github.com/JohnGiorgi/seqeval.git
(saber) $ cd seqeval
(saber) $ pip install .
(saber) $ cd ../
(saber) $ rm -r seqeval

# Install Apex (OPTIONAL)
(saber) $  git clone https://github.com/NVIDIA/apex
(saber) $  cd apex
(saber) $  python setup.py install --cpp_ext --cuda_ext
(saber) $  cd ..
(saber) $  rm -r apex

# Keep track of all requirements in this env so it can be recreated (OPTIONAL)
(saber) $ pip freeze > cc_requirements.txt
```

### Downloading the datasets

Make a directory to store your datasets, e.g.

```sh
(saber) $ mkdir $PROJECT_DIR/saber/datasets
```

Place any datasets you would like to train on in this folder.

### Download a BERT model

Because the compute nodes are air-gapped, you will need to download a BERT model on the login node. Note that you only have to do this _once_.

- If you want to use the default BERT model (BioBert V1.1. ; recommended), simply call a training session and cancel it as soon as training begins

```sh
(saber) $ python -m saber.cli.train --dataset_folder path/to/dataset
```

- If you want to use one of the BERT models from [pytorch-transformers](https://huggingface.co/pytorch-transformers/index.html) (see [here](https://huggingface.co/pytorch-transformers/pretrained_models.html) for list of pre-trained BERT models), first set `saber.constants.PRETRAINED_BERT_MODEL` to your model name and run a training session, cancelling it as soon as training begins (as above).

- If you want to supply your own model, simply set `saber.constants.PRETRAINED_BERT_MODEL` to your model's path on disk. There is no need to run a training session.

### Training
 
To train the model, you will need to create a `train.sh` script. For example:

> (TEMPORARY) Change `saber.constants.MAX_SENT_LEN` to `None`. This will pad/truncate according to the longest sentence in your dataset.

```sh
#!/bin/bash
#SBATCH --account=def-someuser
# Requested resources
#SBATCH --nodes=1
#SBATCH --mem=0
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=10 
# Wall time and job details
#SBATCH --time=1:00:00
#SBATCH --job-name=example
#SBATCH --output=$SCRATCH/output/%j.txt
# Emails me when job starts, ends or fails
#SBATCH --mail-user=example@gmail.com
#SBATCH --mail-type=ALL
# Use this command to run the same job interactively
# salloc --account=def-someuser --nodes=1 --mem=0 --gres=gpu:1 --cpus-per-task=10 --time=0:30:00

# Load required models and activate the enviornment
ENVDIR=~/saber
WORKDIR=/home/johnmg/projects/def-gbader/johnmg/saber

module load python/3.7 cuda/10.0
source $ENVDIR/bin/activate

cd $WORKDIR

# Train the model
python -m saber.cli.train --dataset_folder path/to/dataset
```

Submit this job to the queue with `sbatch train.sh`. To run the same job interactively, use

```sh
salloc --account=def-someuser --nodes=1 --mem=0 --gres=gpu:1 --cpus-per-task=10 --time=0:30:00
```

> Note, on Beluga, you should use a maximum of 10 CPUs per GPU requested.


