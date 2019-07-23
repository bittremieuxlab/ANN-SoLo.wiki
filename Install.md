# Requirements

- Python version: ANN-SoLo requires Python 3.6 or higher.
- Operating system
    - CPU version: Linux and OS X.
    - GPU version: Linux, using an Nvidia CUDA-enabled GPU device.

# Installation

We recommend using [conda](https://docs.conda.io/) to create a separate conda environment for ANN-SoLo:

    conda create -n ann_solo python=3.7

Next, activate this environment:

    conda activate ann_solo

NumPy needs to be available before ANN-SoLo can be installed. We will install the other dependencies at the same time as well:

    conda install configargparse cython joblib matplotlib numba numexpr numpy pandas pyteomics scipy spectrum_utils tqdm -c defaults -c bioconda -c conda-forge

The `mmh3` library is not available as a conda package but can be installed using `pip`:

    pip install mmh3

The Faiss installation depends on a specific GPU version. Please refer to the [Faiss installation instructions](https://github.com/facebookresearch/faiss/blob/master/INSTALL.md) for more information.

To install the CPU-version of Faiss:

    conda install faiss-cpu -c pytorch

To install the GPU-version of Faiss (please make sure your GPU supports the appropriate CUDA version):

    conda install faiss-gpu cudatoolkit=10.0 -c pytorch

Now we can install ANN-SoLo using `pip`:

    pip install ann_solo

You can verify whether ANN-SoLo has been installed correctly using the `ann_solo` command:

    ann_solo -h

Congratulations! You can now start using ANN-SoLo to process your proteomics data.
