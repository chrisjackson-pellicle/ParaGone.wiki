*Documentation current for Paragone version 0.0.1rc*

---

# Welcome to the ParaGone tutorial!

The purpose of this tutorial is to help familiarize you with the format of the input you need and output you should expect from running ParaGone. The tutorial uses a test dataset of paralog sequences for five genes from eleven taxa, as output by HybPiper, together with a fasta file of outgroup sequences.

This tutorial assumes that you have some experience executing programs from the command line on a UNIX-like system. .

## Test dataset

**[Click this link](https://github.com/chrisjackson-pellicle/ParaGone/raw/master/test_dataset.tar.gz) to download the files for the test dataset.** If you installed ParaGone by cloning the repository, the file `test_dataset.tar.gz` will already be in the repository directory. Extract the file by either double-clicking on it, or via a terminal using the command:

```
tar -zxvf test_dataset.tar.gz
```

The extracted directory `test_dataset` contains the following folder and files:


- **`paralog_input`** is a folder containing `*.fasta` files for five genes, namely `4471`, `4527`, `4691`, `4724` and `4744`. Each file contains one or more paralog nucleotide sequences for up to 11 taxa, as output by the HybPiper command `hybpiper paralog_retriever`. The taxon names are: `79678`, `79679`, `79681`, `79682`, `79683`, `79684`, `79685`, `79686`, `79687`, `79688` and `79689`. These sequences are the 'ingroup' sequences/taxa for this test dataset.

  For example, the file `4724_paralogs_all.fasta` contains the sequences :

  ```
  >79689_both_libraries_L001-4
  GTTGGTCCCTTGTTGGATAGTGTGAAATGGGATGATAAAGGTCTGGCAGTGGCAATAGCT
  CAAAATGTCGATACAGGAGCTGTATTAATGCAGGGGTTTATCAACAAAGAAGCCCTTTCA
  ...
  >79686_both_libraries_L001-4.main NODE_1_length_1650_cov_93.972028,GRFT-4724,3,231,87.67,(+),497,1500
  GTTGGTCCCTTGTTGGATAGTGTGAAATGGGATGATAAAGGTCTGGCAGTGGCAATAGCG
  CAAAATGTCGATACAGGAGCTGTATTAATGCAAGGGTTTATCAACAAAGAAGCCCTTTCA
  ...
  >79686_both_libraries_L001-4.1 NODE_3_length_1471_cov_29.048780,GRFT-4724,3,231,79.65,(-),1107,129
  GTTGGTCCCCTGTTGGATAGTGTGAAATGGGATGATAAAGGTCTGGCATTGGCAATAGCT
  CAAAATGTCGATACAGGAGCTGTATTAAAGCAAGGGTTTATCAACAAAGAAGCCCTTTCA
  ...
  etc.
  ```

  As can be seen, only a single sequence is present for taxon `79689`, whereas there are two sequences (putative paralogs) for taxon   `79686`. The `*.fasta` headers of these two sequences have the suffixes `.main` and `.1`; see the HybPiper [wiki](link) for more details.


- **`external_outgroups.fasta`** is a `*.fasta` file containing 'outgroup' sequences for the five genes in this test dataset. There are multiple outgroup sequences for each gene, originating from different outgroup taxa, e.g.:

  ```
  >AJFN-4471
  AATGTTATACAGGATGAAGAGAAACTGAATACTGCAAACTCCGATTGGATGCGGAAATAC
  AAAGGCTCAAGTAAGCTTATGCTCCAACCTAGGAGCACCGAGGAGGTTTCACAGATACTT
  ...
  >AMBTR-4471
  AGTGTTATTCAAGATGAAGATGTATTGTCGACAGCCAATGTGGATTGGATGCGGAAATAT
  AAGGGCTCGAGTCAGCTTTTACTTAAACCTAGGAACACTAACGAGGTATCCAAGATTCTA
  ...
  ...
  ...
  >AMBTR-4527
  GAGGAGCGGGTGATTGCCTTGGTCGTTGGTGGTGGGGGTAGAGAACATGCTCTATGCTAT
  GCTTTGCAGCGTTCACCATCTTGTGATGCTGTCTTTTGTGCTCCGGGAAATGCTGGGATT
  ...
  >AMBTR-4527
  GAGGAGCGGGTGATTGCCTTGGTCGTTGGTGGTGGGGGTAGAGAACATGCTCTATGCTAT
  GCTTTGCAGCGTTCACCATCTTGTGATGCTGTCTTTTGTGCTCCGGGAAATGCTGGGATT
  ...
  etc.
  ```

- **`run_paragone_test_dataset.sh`** is a shell script. It contains a few of the example commands we will cover in this tutorial. The script can be run from within the test_dataset directory simply by:

  ```
  ./run_paragone_test_dataset.sh
  ```

  All of the commands in the bash script will be covered in more detail in the following sections.

## Running ParaGone

The full ParaGone pipeline can by run with a single command (see [here](link)). Alternatively, if you would like to run the pipeline in stages, you can use six separate commands. This latter approach can be useful e.g. when running the pipeline on a HPC cluster, where wall time is a limitation. This tutorial will describe the stage-by-stage method of running the pipeline.   

ParaGone requires a folder of `*.fasta` files. Each `*.fasta` file should contain paralog sequences for a single gene, for all samples of interest. 

As described [here](link), some of the paralogy resolution algorithms implemented by ParaGone (as originally implemented by Yang and Smith 2014) require designated outgroups in the phylogenetic trees analysed for paralogs, and hence designated outgroup sequences need to be supplied. If your paralog `*.fasta` files already contain your outgroup taxa along with your ingroups, these outgroup sequences (here called 'internal outgroups') can be specified as described [here](link). Alternatively, or additionally, you can supply outgroup sequences for each gene via an additional `*.fasta` file; in this scenario, these outgroups are called 'external outgroups'. This tutorial uses an additional file of 'external outgroups`.


### Step 1

In the first step of the pipeline the input files are checked, file and sequence names are sanitised, and per-gene outgroup coverage is assessed. Then, the paralog `*.fasta` files are aligned using `MAFFT`, and the terminal ends of each alignment are trimmed using `trimal` to remove poorly aligned regions. Finally, any regions within each sequence that align poorly (due to e.g. assembly errors) are removed using HmmCleaner.pl.

From within the `test_dataset` directory, run the command:

```
paragone check_and_align paralog_input --external_outgroups_file external_outgroups.fasta --pool 1 --threads 1
```

The following folders will be produced:

- **`00_logs_and_reports`**

- **`01_input_paralog_fasta_with_sanitised_filenames`**

- **`02_alignments`**

- **`03_alignments_trimmed`**

- **`04_alignments_trimmed_hmmcleaned`**

...along with the file:

- **`external_outgroups_sanitised.fasta`**

The alignments can be checked by opening them in an alignment viewer. Importantly, you should check the outgroup coverage report, located at `00_logs_and_reports -> reports -> outgroup_coverage_report.tsv`. Open the file in a spreadsheet program (Excel, Numbers, Calc, etc.) and check that your per-gene outgroup coverage is as expected. For this test dataset, the `outgroup_coverage_report.tsv` file contains:

| Gene_name | Internal_outgroup_taxa | External_outgroup_taxa |
| -------- | -------- |-------- |
| 4744 || No external outgroup |
| 4724 || AWJM;AXBO;AMBTR;BEFC;GRFT;HLJG;KRJP;LYPZ;MWYQ;NAUM;ORYSA;PPQR;SMMC;TIUZ;UHJR;UMUL;XHKT;SIBR;EJBY |
| 4527 || AMBTR;BERS;GRFT;HAEU;JEPE;NUZN;RCUX;TIUZ;ZENX |
| 4471 || AJFN;AMBTR;SESAME2;CCID;EDXZ;IDAU;MRKX;NGRR;NHUA;NNOK;ORYSA;QUTB;TIUZ;TJLC;TVSH;VUSY;XFJG;XXYA |
| 4691 || AMBTR;SESAME2;BHYC;IDAU;KXSK;ORYSA;QUTB;THHD;TZWR;UMUL;VLNB;VQFW;XRLM;XXYA;SIBR |


As expected, no gene has a corresponding internal outgroup (as none were specified), whereas multiple external outgroup sequences were detected in the `external_outgroups.fasta` file provided for four out of five genes. Note that gene `4744` has no associated outgroups. For the paralogy resolution algorithms MO, RT, and 1to1, any gene tree containing more than one tip for at least one taxon (i.e., putative paralogs) but no designated outgroups will be skipped. In the case of gene `4744`, no taxon contains putative paralogs, and so we won't worry about the lack of outgroups here. 









