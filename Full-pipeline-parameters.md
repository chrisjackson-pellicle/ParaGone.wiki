*Documentation current for ParaGone version 0.0.1rc [IN PROGRESS]*

---

- [Full pipeline parameters](#full-pipeline-parameters)
  * [1.0 **`paragone check_and_align`**](#10-paragone-check_and_align)
  * [2.0 **`paragone alignment_to_tree`**](#20-paragone-alignment_to_tree)
  * [3.0 **`paragone qc_trees_and_extract_fasta`**](#30-paragone-qc_trees_and_extract_fasta)
  * [4.0 **`paragone align_selected_and_tree`**](#40-paragone-align_selected_and_tree)
  * [5.0 **`paragone prune_paralogs`**](#50-paragone-prune_paralogs)
  * [6.0 **`paragone final_alignments`**](#60-paragone-final_alignments)
  * [7.0 **`paragone full_pipeline`**](#70-paragone-full_pipeline)


This page provides the full options and parameters for each subcommand, along with additional explanations and links where necessary. The available subcommands can be viewed using the command `paragone --help` :

```
usage: paragone [-h] [--version]  ...

optional arguments:
  -h, --help            show this help message and exit
  --version, -v         Print the ParaGone version number.

Subcommands for paragone:
  
    check_and_align     Check input files and outgroup coverage;
                        generate per-gene paralog alignments;
                        trim and/or clean alignments (optional)
    alignment_to_tree   Generate phylogenetic trees from alignments
    qc_trees_and_extract_fasta
                        Quality control trees;
                        extract fasta sequences corresponding to remaining tips
    align_selected_and_tree
                        Align selected fasta seqs for each subtree, and generate a new tree
    prune_paralogs      Prune paralogs from tree using one or more of the algorithms: 
                        Monophyletic Outgroups (MO), RooTed ingroups (RT), Maximum Inclusion (MI)
    final_alignments    Recover fasta sequences for pruned trees;
                        strip names of paralog designations (e.g. .main, .0, .1 etc);
                        perform final alignments
    full_pipeline       Run all steps of the ParaGone pipeline.

To view parameters and help for a subcommand, use e.g. "check_and_align --help"
```


## 1.0 **`paragone check_and_align`**

```
usage: paragone check_and_align [-h]
                                [--gene_name_delimiter GENE_NAME_DELIMITER]
                                [--gene_name_field_num GENE_NAME_FIELD_NUM]
                                [--external_outgroups_file EXTERNAL_OUTGROUPS_FILE]
                                [--external_outgroup EXTERNAL_OUTGROUPS]
                                [--internal_outgroup INTERNAL_OUTGROUPS]
                                [--pool POOL] [--threads THREADS]
                                [--no_stitched_contigs]
                                [--mafft_algorithm MAFFT_ALGORITHM]
                                [--no_trimming] [--no_cleaning]
                                [--run_profiler]
                                gene_fasta_directory

positional arguments:
  gene_fasta_directory  Directory contains fasta files with paralog sequences

optional arguments:
  -h, --help            show this help message and exit
  --gene_name_delimiter GENE_NAME_DELIMITER
                        Delimiter in paralog filename to extract gene name.
                        Default is: _
  --gene_name_field_num GENE_NAME_FIELD_NUM
                        From paralog filename, number of fields to extract
                        gene name. Default is: 1
  --external_outgroups_file EXTERNAL_OUTGROUPS_FILE
                        File in fasta format with additional outgroup
                        sequences to add to each gene
  --external_outgroup EXTERNAL_OUTGROUPS
                        If a taxon name is provided, only use these sequences
                        from the user-provided external_outgroups_file. Note
                        that this parameter can be specified one ore more
                        times.
  --internal_outgroup INTERNAL_OUTGROUPS
                        Taxon name to use as an internal outgroup (i.e.
                        present in input paralog files). Note that this
                        parameter can be specified one or more times.
  --pool POOL           Number of alignments to run concurrently. Default is:
                        1
  --threads THREADS     Number of threads to use for each concurrent
                        alignment. Default is: 1
  --no_stitched_contigs
                        If specified, realign mafft alignments with clustal
                        omega. Default is: False
  --mafft_algorithm MAFFT_ALGORITHM
                        Algorithm to use for mafft alignments. Default is:
                        auto
  --no_trimming         No not trim alignments using Trimal. Default is: False
  --no_cleaning         No not clean alignments using HmmCleaner.pl. Default
                        is: False
  --run_profiler        If supplied, run the subcommand using cProfile. Saves
                        a *.csv file of results
```

**Additional information:**

**`--gene_name_delimiter`**. Paragone takes output from the HybPiper command `hybpiper paralog_retriever`. The fasta files produced by this HybPiper command have file names such as `4527_paralogs_all.fasta`, where `4527` is the gene name. The fasta sequences within the files are labelled with taxon names only; ParaGone therefore identifies the gene for each paralog fasta file by splitting the filename based on the `--gene_name_delimiter` character (default is an underscore "_"), and taking the first field. Note that the number of fields to use for the gene name can be adjusted using the `--gene_name_field_num` parameter.


**`--run_profiler`**

When this flag is supplied, the `paragone check_and_align` command will be run using the Python profiler `cProfile` (see https://docs.python.org/3/library/profile.html). A `*.csv` file of results will be written. This can be useful when e.g. debugging I/O bottlenecks on different computers/HPCs.



## 2.0 **`paragone alignment_to_tree`**

```
usage: paragone alignment_to_tree [-h] [--pool POOL] [--threads THREADS]
                                  [--generate_bootstraps] [--use_fasttree]
                                  [--run_profiler]
                                  alignment_directory

positional arguments:
  alignment_directory   directory containing fasta alignment files

optional arguments:
  -h, --help            show this help message and exit
  --pool POOL           Number of trees to run concurrently. Default is: 1
  --threads THREADS     Number of threads to use for each concurrent tree.
                        Default is: 1
  --generate_bootstraps
                        Create bootstraps for trees using UFBoot. Default is:
                        False
  --use_fasttree        Use FastTree instead of IQTREE. Default is: False
  --run_profiler        If supplied, run the subcommand using cProfile. Saves
                        a *.csv file of results
```

## 3.0 **`paragone qc_trees_and_extract_fasta`**

```
usage: paragone qc_trees_and_extract_fasta [-h] [--min_tips MIN_TIPS]
                                           [--trim_tips_relative_cutoff TRIM_TIPS_RELATIVE_CUTOFF]
                                           [--trim_tips_absolute_cutoff TRIM_TIPS_ABSOLUTE_CUTOFF]
                                           [--mask_tips_alignment_file_suffix MASK_TIPS_ALIGNMENT_FILE_SUFFIX]
                                           [--mask_tips_remove_paraphyletic_tips]
                                           [--cut_deep_paralogs_internal_branch_length_cutoff CUT_DEEP_PARALOGS_INTERNAL_BRANCH_LENGTH_CUTOFF]
                                           [--run_profiler]
                                           mask_tips_alignment_directory

positional arguments:
  mask_tips_alignment_directory
                        directory containing original fasta alignment files

optional arguments:
  -h, --help            show this help message and exit
  --min_tips MIN_TIPS   The minimum number of tips in a tree after
                        trimming/masking tips or pruning deep paralogs; if
                        below this value, no output tree is written. Default
                        is: 4
  --trim_tips_relative_cutoff TRIM_TIPS_RELATIVE_CUTOFF
                        Relative cutoff for removing tree tips. Default is:
                        0.2
  --trim_tips_absolute_cutoff TRIM_TIPS_ABSOLUTE_CUTOFF
                        Absolute cutoff for removing tree tips. Default is:
                        0.4
  --mask_tips_alignment_file_suffix MASK_TIPS_ALIGNMENT_FILE_SUFFIX
                        Suffix for alignment files. Default is: .fasta
  --mask_tips_remove_paraphyletic_tips
                        Remove paraphyletic tree tips. Default is: False
  --cut_deep_paralogs_internal_branch_length_cutoff CUT_DEEP_PARALOGS_INTERNAL_BRANCH_LENGTH_CUTOFF
                        Internal branch length cutoff cutting tree. Default
                        is: 0.3
  --run_profiler        If supplied, run the subcommand using cProfile. Saves
                        a *.csv file of results
```

## 4.0 **`paragone align_selected_and_tree`**

```
usage: paragone align_selected_and_tree [-h] [--pool POOL] [--threads THREADS]
                                        [--no_stitched_contigs]
                                        [--mafft_algorithm MAFFT_ALGORITHM]
                                        [--no_trimming]
                                        [--external_outgroups_file EXTERNAL_OUTGROUPS_FILE]
                                        [--external_outgroup EXTERNAL_OUTGROUPS]
                                        [--internal_outgroup INTERNAL_OUTGROUPS]
                                        [--generate_bootstraps]
                                        [--use_fasttree] [--run_profiler]
                                        selected_alignment_directory
                                        qc_alignment_directory

positional arguments:
  selected_alignment_directory
                        directory containing selected alignment files
                        corresponding to subtrees
  qc_alignment_directory
                        directory containing quality controlled alignment
                        files

optional arguments:
  -h, --help            show this help message and exit
  --pool POOL           Number of alignments/trees to run concurrently.
                        Default is: 1
  --threads THREADS     Number of threads to use for each concurrent
                        alignment/tree. Default is: 1
  --no_stitched_contigs
                        If specified, realign mafft alignments with clustal
                        omega. Default is: False
  --mafft_algorithm MAFFT_ALGORITHM
                        Algorithm to use for mafft alignments. Default is:
                        auto
  --no_trimming         No not trim alignments using Trimal. Default is: False
  --external_outgroups_file EXTERNAL_OUTGROUPS_FILE
                        file in fasta format with additional outgroup
                        sequences to add to each gene
  --external_outgroup EXTERNAL_OUTGROUPS
                        If one or more taxon names are provided, only use
                        these sequences from the user-provided
                        external_outgroups_file
  --internal_outgroup INTERNAL_OUTGROUPS
                        Taxon name to use as an internal outgroup (i.e.
                        present in input paralog files). Note that this
                        parameter can be specified one or more times.
  --generate_bootstraps
                        Create bootstraps for trees using UFBoot. Default is:
                        False
  --use_fasttree        Use FastTree instead of IQTREE. Default is: False
  --run_profiler        If supplied, run the subcommand using cProfile. Saves
                        a *.csv file of results
```

## 5.0 **`paragone prune_paralogs`**

```
usage: paragone prune_paralogs [-h] [--mo] [--mi] [--rt]
                               [--minimum_taxa MINIMUM_TAXA]
                               [--ignore_1to1_orthologs]
                               [--relative_tip_cutoff RELATIVE_TIP_CUTOFF]
                               [--absolute_tip_cutoff ABSOLUTE_TIP_CUTOFF]
                               [--run_profiler]

optional arguments:
  -h, --help            show this help message and exit
  --mo                  Run the Monophyletic Outgroups (MO) algorithm
  --mi                  Run the Maximum Inclusion (MI) algorithm
  --rt                  Run the RooTed ingroups (RT) algorithm
  --minimum_taxa MINIMUM_TAXA
                        Minimum number of taxa required. Default is: 4
  --ignore_1to1_orthologs
                        Output 1to1 orthologs, i.e. trees with no paralogs.
                        Default is: False
  --relative_tip_cutoff RELATIVE_TIP_CUTOFF
                        Relative tip cut-off threshold. Default is: 0.2
  --absolute_tip_cutoff ABSOLUTE_TIP_CUTOFF
                        Absolute tip cut-off threshold. Default is: 0.4
  --run_profiler        If supplied, run the subcommand using cProfile. Saves
                        a *.csv file of results
```


## 6.0 **`paragone final_alignments`**

```
usage: paragone final_alignments [-h] [--mo] [--mi] [--rt] [--pool POOL]
                                 [--threads THREADS] [--no_stitched_contigs]
                                 [--mafft_algorithm MAFFT_ALGORITHM]
                                 [--no_trimming] [--run_profiler]
                                 [--keep_intermediate_files]

optional arguments:
  -h, --help            show this help message and exit
  --mo                  Run the Monophyletic Outgroups (MO) algorithm
  --mi                  Run the Maximum Inclusion (MI) algorithm
  --rt                  Run the RooTed ingroups (RT) algorithm
  --pool POOL           Number of alignments to run concurrently. Default is:
                        1
  --threads THREADS     Number of threads to use for each concurrent
                        alignment. Default is: 1
  --no_stitched_contigs
                        If specified, realign mafft alignments with clustal
                        omega. Default is: False
  --mafft_algorithm MAFFT_ALGORITHM
                        Algorithm to use for mafft alignments. Default is:
                        auto
  --no_trimming         No not trim alignments using Trimal. Default is: False
  --run_profiler        If supplied, run the subcommand using cProfile. Saves
                        a *.csv file of results
  --keep_intermediate_files
                        Keep all intermediate files and folders. Default is:
                        False

```
  
## 7.0 **`paragone full_pipeline`**

```
usage: paragone full_pipeline [-h] [--gene_name_delimiter GENE_NAME_DELIMITER]
                              [--gene_name_field_num GENE_NAME_FIELD_NUM]
                              [--external_outgroups_file EXTERNAL_OUTGROUPS_FILE]
                              [--external_outgroup EXTERNAL_OUTGROUPS]
                              [--internal_outgroup INTERNAL_OUTGROUPS]
                              [--pool POOL] [--threads THREADS]
                              [--no_stitched_contigs]
                              [--mafft_algorithm MAFFT_ALGORITHM]
                              [--no_trimming] [--no_cleaning]
                              [--generate_bootstraps] [--use_fasttree]
                              [--run_profiler] [--min_tips MIN_TIPS]
                              [--trim_tips_relative_cutoff TRIM_TIPS_RELATIVE_CUTOFF]
                              [--trim_tips_absolute_cutoff TRIM_TIPS_ABSOLUTE_CUTOFF]
                              [--mask_tips_remove_paraphyletic_tips]
                              [--cut_deep_paralogs_internal_branch_length_cutoff CUT_DEEP_PARALOGS_INTERNAL_BRANCH_LENGTH_CUTOFF]
                              [--cut_deep_paralogs_minimum_number_taxa CUT_DEEP_PARALOGS_MINIMUM_NUMBER_TAXA]
                              [--mo] [--mi] [--rt]
                              [--minimum_taxa MINIMUM_TAXA]
                              [--ignore_1to1_orthologs]
                              [--keep_intermediate_files]
                              gene_fasta_directory

positional arguments:
  gene_fasta_directory  Directory contains fasta files with paralog sequences

optional arguments:
  -h, --help            show this help message and exit
  --gene_name_delimiter GENE_NAME_DELIMITER
                        Delimiter in paralog filename to extract gene name.
                        Default is: _
  --gene_name_field_num GENE_NAME_FIELD_NUM
                        From paralog filename, number of fields to extract
                        gene name. Default is: 1
  --external_outgroups_file EXTERNAL_OUTGROUPS_FILE
                        File in fasta format with additional outgroup
                        sequences to add to each gene
  --external_outgroup EXTERNAL_OUTGROUPS
                        If a taxon name is provided, only use these sequences
                        from the user-provided external_outgroups_file. Note
                        that this parameter can be specified one ore more
                        times.
  --internal_outgroup INTERNAL_OUTGROUPS
                        Taxon name to use as an internal outgroup (i.e.
                        present in input paralog files). Note that this
                        parameter can be specified one or more times.
  --pool POOL           Number of alignments to run concurrently. Default is:
                        1
  --threads THREADS     Number of threads to use for each concurrent
                        alignment. Default is: 1
  --no_stitched_contigs
                        If specified, realign mafft alignments with clustal
                        omega. Default is: False
  --mafft_algorithm MAFFT_ALGORITHM
                        Algorithm to use for mafft alignments. Default is:
                        auto
  --no_trimming         No not trim alignments using Trimal. Default is: False
  --no_cleaning         No not clean alignments using HmmCleaner.pl. Default
                        is: False
  --generate_bootstraps
                        Create bootstraps for trees using UFBoot. Default is:
                        False
  --use_fasttree        Use FastTree instead of IQTREE. Default is: False
  --run_profiler        If supplied, run the subcommand using cProfile. Saves
                        a *.csv file of results
  --min_tips MIN_TIPS   The minimum number of tips in a tree after
                        trimming/masking tips or pruning deep paralogs; if
                        below this value, no output tree is written. Default
                        is: 4
  --trim_tips_relative_cutoff TRIM_TIPS_RELATIVE_CUTOFF
                        Relative cutoff for removing tree tips. Default is:
                        0.2
  --trim_tips_absolute_cutoff TRIM_TIPS_ABSOLUTE_CUTOFF
                        Absolute cutoff for removing tree tips. Default is:
                        0.4
  --mask_tips_remove_paraphyletic_tips
                        Remove paraphyletic tree tips. Default is: False
  --cut_deep_paralogs_internal_branch_length_cutoff CUT_DEEP_PARALOGS_INTERNAL_BRANCH_LENGTH_CUTOFF
                        Internal branch length cutoff cutting tree. Default
                        is: 0.3
  --cut_deep_paralogs_minimum_number_taxa CUT_DEEP_PARALOGS_MINIMUM_NUMBER_TAXA
                        Minimum number of taxa in tree for tree to be
                        retained. Default is: 4
  --mo                  Run the Monophyletic Outgroups (MO) algorithm
  --mi                  Run the Maximum Inclusion (MI) algorithm
  --rt                  Run the RooTed ingroups (RT) algorithm
  --minimum_taxa MINIMUM_TAXA
                        Minimum number of taxa required. Default is: 4
  --ignore_1to1_orthologs
                        Output 1to1 orthologs, i.e. trees with no paralogs.
                        Default is: False
  --keep_intermediate_files
                        Keep all intermediate files and folders. Default is:
                        False

```