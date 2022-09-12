This page describes how to set up the project.

# Get the pipeline

We recommend cloning the repository to your computer using [**git**](https://git-scm.com/).
You can also download a ZIP file of the repository [from here](https://github.com/theislab/atlas-feature-selection-benchmark/archive/refs/heads/main.zip) but that is not recommended in most cases.

If you wish to contribute to the repository in most cases you will need to [create your own fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) and use that to submit [pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests).

# Installation

Most of the dependencies for the project are managed automatically but you will need to install these tools manually.

## **conda**

**conda** is a package management system that we use to manage most of the requirements for the project.
You can install **conda** using the [instructions here](https://conda.io/projects/conda/en/latest/user-guide/install/index.html).

## **Nextflow**

**Nextflow** is a workflow management tool that we use to build the benchmarking pipeline.
You can create a standalone **Nextflow** binary using the instructions on the [**Nextflow** home page](https://www.nextflow.io/).
If you do this you will need to make sure the created file is included in your `PATH`.

Alternatively, you can install **Nextflow** using **conda**:

```shell
# These commands set up the bioconda channel if you haven't already
# conda config --add channels defaults
# conda config --add channels bioconda
# conda config --add channels conda-forge
# conda config --set channel_priority strict

# Install Nextflow
conda install nextflow
```