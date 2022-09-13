The benchmarking pipeline follows the common structure of _datasets_, _methods_ and _metrics_.
There are also some common stages that put these all together.

This page describes the structure of the pipeline, for details of the interface between different stages see the [[API]] page.

This schematic shows the overall structure of the pipeline:

![pipeline](https://user-images.githubusercontent.com/6869320/189872877-f2eb44b9-bc53-4713-aba4-6498e5a40dc0.png)

We start with a set of datasets.
After downloading these they are prepared in a standard way so that they contain raw counts and annotations for batch and cell label. 
Each dataset is split into a reference set, which is used to produce an integrated "atlas", and a query set that is mapped onto that atlas.

A set of feature selection methods is applied to each dataset and each combination of dataset and selected features is integrated to produce a shared embedding.
It is important to note here that we are evaluating the feature selection methods, not the integration methods.
So while we look at many different ways of selecting features we only consider two integration methods.
These are scVI, which is a deep-learning method that is based on a conditional variational autoencoder, and scANVI which refines an scVI model by considering cell labels as well as batches.
These methods were chosen because they have been shown to [perform well across a range of scenarios](https://www.nature.com/articles/s41592-021-01336-8), are computationally efficient and allow easy mapping of queries.
We include both scVI and scANVI to assess the effect of considering cell labels and whether this can overcome limitations in feature selection methods.
Both methods are available in the [scvi-tools](https://scvi-tools.org/) package.

Once we have an integrated embedding the corresponding query is mapped onto the reference.
Cell labels are then transferred from the reference to the query by training (and optimising) a [LightGBM](https://lightgbm.readthedocs.io/en/v3.3.2/0) model on the integrated dimensions.

Two types of metrics are used to evaluate performance.
The integration metrics assess the integrated embedding of the reference and its ability to remove batch effects while conserving biological variation.
The classification metrics assess the transfer of labels from the reference to the query and whether cells in the query are correctly labelled.

Once all the metrics are computed they are combined and a report is produced displaying the results.

The image below shows more detail of the pipeline after running it on a minimal test set of datasets, methods and metrics.

![pipeline_dag](https://user-images.githubusercontent.com/6869320/189879825-cbddb8e6-a623-44dd-b75e-559d54083137.png)
