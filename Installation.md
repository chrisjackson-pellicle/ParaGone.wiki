*Documentation current for ParaGone version 1.1.2*

---

ParaGone can be installed a number of different ways:

#### 1)    Installation using conda (strongly recommended)

If you don't already have conda installed, see [here](https://docs.conda.io/en/latest/miniconda.html) for instructions on downloading and installing miniconda.

To avoid issues with incompatible conda package versions, we strongly recommend creating a new conda environment for ParaGone, e.g.:

```
conda create --name paragone
```

Before installing ParaGone, make sure you have the conda channels `bioconda` and `conda-forge` added by following the instructions [here](https://bioconda.github.io/#usage). The commands required are:

```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```


Then, activate the environment and install ParaGone:

```
conda activate paragone
conda install paragone
```

Alternatively, you can create the environment and install ParaGone with a single command, then activate the environment:

```
conda create -n paragone paragone
conda activate paragone
```

You should then be able to run the command `paragone` or `paragone --help`.

---
> [!IMPORTANT]
> **IMPORTANT INFORMATION FOR MAC USERS WITH APPLE SILICON (M1/M2/M3 chips with ARM64 architecture)**.
> 
> There is currently no native ARM64 conda package for ParaGone that can be installed on recent Macs with M1/M2/M3 chips. Instead, users will need to create an x86 (i.e. the chip architecture used in older Intel-based Macs) conda environment and install ParaGone there. ParaGone will then run using [Rosetta 2](https://support.apple.com/en-us/102527).   
>
> Note that you can do this even if you have the 'Apple M1' version of Miniconda installed. Use the following commands:
>
> ```
> CONDA_SUBDIR=osx-64 conda create -n paragone
> conda activate paragone
> conda config --env --set subdir osx-64
>```
> 
> Then, add the `bioconda` and `conda-forge` conda channels (see below), and install ParaGone with the command:
> ```
> conda install paragone
>```
---


#### 2)    Manual installation of pipeline and dependencies

If you prefer, you can manually install the ParaGone [dependencies](#Dependencies), and then manually install ParaGone. Once the dependencies are installed and in your `$PATH`, clone the ParaGone repository from GitHub:

```
git clone https://github.com/chrisjackson-pellicle/ParaGone.git
```

Move in to the repo directory and install ParaGone using `pip`:

```
cd ParaGone
pip install .
```

You should then be able to run the command `paragone` or `paragone --help`.


# Dependencies
* [Python](https://www.python.org/downloads/) >=3.6,<=3.9.16 (this maximum version constraint is due to an [issue](https://github.com/uym2/TreeShrink/issues/33) with Treeshrink), along with the Python libraries:
    * [progressbar2](https://github.com/WoLpH/python-progressbar). The conda install can be found [here](https://anaconda.org/conda-forge/progressbar2).
    * [ete3](http://etetoolkit.org/)
    * [biopython](http://biopython.org/wiki/Main_Page) 1.79 or later
    
* [MAFFT](https://mafft.cbrc.jp/alignment/software/)
* [ClustalOmega](http://www.clustal.org/omega/)
* [Julia](https://julialang.org/downloads/)  **NEW for version 1.1.0**, along with the Julia module:
  * [ArgParse](https://carlobaldassi.github.io/ArgParse.jl/latest/)
* [TAPER](https://github.com/chaoszhang/TAPER). The TAPER script [correction_multi.jl](https://github.com/chaoszhang/TAPER/blob/master/correction_multi.jl) should be in your `$PATH` and it should be executable. **NEW for version 1.1.0**. TAPER replaces [HmmCleaner.pl](https://metacpan.org/dist/Bio-MUST-Apps-HmmCleaner/view/bin/HmmCleaner.pl) in ParaGone version 1.1.0
* [Trimal](http://trimal.cgenomics.org/downloads) version 1.4
* [IQTREE](http://www.iqtree.org/)  
* [FastTreeMP](http://www.microbesonline.org/fasttree/#Install)
* [TreeShrink](https://github.com/uym2/TreeShrink)


