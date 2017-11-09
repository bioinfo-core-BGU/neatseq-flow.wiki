<img src="https://github.com/bioinfo-core-BGU/neatseq-flow/blob/master/doc/source/figs/NeatSeq_Flow_logo.png" width="400">

# **NeatSeq-Flow**: A Lightweight Software for Efficient Execution of High Throughput Sequencing Workflows.

[![Documentation Status](https://readthedocs.org/projects/neatseq-flow/badge/?version=latest)](http://neatseq-flow.readthedocs.io/en/latest/?badge=latest)

## Download

1. Clone the package from github:

`git clone https://github.com/bioinfo-core-BGU/neatseq-flow.git`

2. You may have to install two `python` dependencies: `yaml` and `bunch`. This can be done with:

`pip install yaml bunch`

3. Clone the package of modules from github:

`git clone https://github.com/bioinfo-core-BGU/neatseq-flow-modules.git`


## Getting started

Create a new directory anywhere, `cd` into it and execute the following commands ($NSF_main is the directory where NeatSeq-Flow is installed):

    python $NSF_main/neatseq_flow.py                              \
        --sample_file $NSF_main/YAML_pipelines/PE_tabular.nsfs    \
        --param_file  $NSF_main/YAML_pipelines/mapping.yaml       \
        --message     "an informative message"

## Documentation

Full documentation of **NeatSeq-Flow** is available on [ReadTheDocs](http://neatseq-flow.readthedocs.io/en/latest/).

## What is NeatSeq-Flow and why use it?

* A bioinformatics workflow (WF) is a series of computer programs called sequentially, sometimes on hundreds or even thousands of samples.
* NeatSeq-flow creates human readable and self explanatory shell scripts for execution on computer grids. 
* The hyrachically-organised scripts are then executed by running a master-script.
* The main benefits in using NeatSeq-flow are:
	* the user has full control over the WF execution;
	* the cluster job scheduler ensures correct execution order and enforces dependencies;
	* simple, cross-platform installation; 
	* scripts and output files are neatly organized;
	* utilization of cluster parallelization capabilities;
	* documentation, version control as well as time & memory usage reports and 
	* adding modules and expanding existing WFs requires only basic python skills.


## Brief description

* NeatSeq-Flow is a cross-platform, easy-to-install, no-dependency python package.
* It creates workflow scripts for high throughput sequencing data, which are executed automatically on a computer cluster, fully under control of the user.
* The cluster job scheduler controls execution order.
* NeatSeq-Flow:
	* creates a directory structure for tidy storing of shell scripts and workflow outputs;
	* utilizes cluster parallelization capabilities;
	* is easily expandable with new modules;
	* records information about files produced by the scripts and
	* provides documentation, version control and time & memory usage reports.

## Authors

### Main author: 

**Dr. Menachem Sklarz** <sup>*</sup>

### Contributing authors:

**Dr. Michal Gordon** <sup>*</sup>

**Dr. Liron Levin** <sup>*</sup>

<sup>*</sup> [Bioinformatics core facility](http://in.bgu.ac.il/en/bioinfo/Pages/default.aspx), National Institute of Biotechnology in the Negev, Ben Gurion University.

[NeatSeq-Flow website](http://in.bgu.ac.il/en/bioinfo/Pages/software/neatseq-flow.aspx)


## Contact

Please contact Menachem Sklarz at: [sklarz@bgu.ac.il](mailto:sklarz@bgu.ac.il)

## Citation

Menachem Y. Sklarz, Michal Gordon, Vered Chalifa-Caspi (2017) **NeatSeq-Flow: A Lightweight Software for Efficient Execution of High Throughput Sequencing Workflows**. [bioRxiv doi: 10.1101/173005](http://www.biorxiv.org/content/early/2017/08/08/173005)
