*Documentation current for ParaGone version 1.1.0*

---

- [Full pipeline parameters](#full-pipeline-parameters)
  * [1.0 **`paragone check_and_align`**](#10-paragone-check_and_align)
  * [2.0 **`paragone alignment_to_tree`**](#20-paragone-alignment_to_tree)
  * [3.0 **`paragone qc_trees_and_extract_fasta`**](#30-paragone-qc_trees_and_extract_fasta)
  * [4.0 **`paragone align_selected_and_tree`**](#40-paragone-align_selected_and_tree)
  * [5.0 **`paragone prune_paralogs`**](#50-paragone-prune_paralogs)
  * [6.0 **`paragone final_alignments`**](#60-paragone-final_alignments)
  * [7.0 **`paragone full_pipeline`**](#70-paragone-full_pipeline)
  * [8.0 **`paragone delete_intermediate_files`**](#80-paragone-delete_intermediate_files)


This page provides the full options and parameters for each subcommand, along with additional explanations and links where necessary. The available subcommands can be viewed using the command `paragone --help` :

```
usage: paragone [-h] [--version]  ...

options:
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
    delete_intermediate_files
                        Deletes all intermediate files and folders after the full pipline has been run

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
                                [--use_clustal]
                                [--mafft_algorithm MAFFT_ALGORITHM]
                                [--mafft_adjustdirection] [--no_trimming]
                                [--trimal_terminalonly_off]
                                [--trimal_gapthreshold TRIMAL_GAPTHRESHOLD]
                                [--trimal_simthreshold TRIMAL_SIMTHRESHOLD]
                                [--trimal_cons TRIMAL_CONS] [--trimal_nogaps]
                                [--trimal_noallgaps]
                                [--trimal_gappyout | --trimal_strict | --trimal_strictplus | --trimal_automated1]
                                [--trimal_block TRIMAL_BLOCK]
                                [--trimal_resoverlap TRIMAL_RESOVERLAP]
                                [--trimal_seqoverlap TRIMAL_SEQOVERLAP]
                                [--trimal_w TRIMAL_W] [--trimal_gw TRIMAL_GW]
                                [--trimal_sw TRIMAL_SW] [--no_cleaning]
                                [--cleaning_cutoff CLEANING_CUTOFF]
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
  --use_clustal         If specified, alignments are performed using Clustal
                        Omega rather than MAFFT. If the flag "--
                        mafft_adjustdirection" is also provided, alignments
                        are performed with MAFFT first, followed by
                        realignment using with Clustal Omega. Default is:
                        False
  --mafft_algorithm MAFFT_ALGORITHM
                        Algorithm to use for MAFFT alignments. Default is:
                        auto
  --mafft_adjustdirection
                        Allow MAFFT to generate reverse complement sequences,
                        as necessary, and align them together with the
                        remaining sequences. Note that the first sequence is
                        assumed to be in the correct orientation. Default is:
                        False
  --no_trimming         Do not trim alignments using Trimal. Default is: False
  --trimal_terminalonly_off
                        Consider all alignment positions when trimming using
                        Trimal, rather than only terminal columns. Default is:
                        False
  --trimal_gapthreshold TRIMAL_GAPTHRESHOLD
                        1 - (fraction of sequences with a gap allowed) when
                        trimming alignments with Trimal. Range: [0 - 1].
                        Default is: 0.12
  --trimal_simthreshold TRIMAL_SIMTHRESHOLD
                        Trimal minimum average similarity allowed when
                        trimming alignments with Trimal. Range: [0 - 1]
  --trimal_cons TRIMAL_CONS
                        Minimum percentage of positions in the original
                        alignment to conserve when trimming alignments with
                        Trimal. Range: [0 - 100].
  --trimal_nogaps       Remove all positions with gaps in the alignment when
                        trimming. Default is: False
  --trimal_noallgaps    Remove columns composed only by gaps when trimming
                        alignments. Default is: False
  --trimal_gappyout     When trimming alignments with Trimal, use the
                        automated selection on "gappyout" mode. This method
                        only uses information based on gaps distribution
  --trimal_strict       When trimming alignments with Trimal, use the
                        automated selection on "strict" mode.
  --trimal_strictplus   When trimming alignments with Trimal, use the
                        automated selection on "strictplus" mode.
  --trimal_automated1   When trimming alignments with Trimal,use a heuristic
                        selection of the automatic method based on similarity
                        statistics.
  --trimal_block TRIMAL_BLOCK
                        Minimum column block size to be kept in the trimmed
                        alignment. Available with manual and automatic
                        (gappyout) methods when trimming alignments with
                        Trimal.
  --trimal_resoverlap TRIMAL_RESOVERLAP
                        Minimum overlap of a positions with other positions in
                        the column to be considered a "good position" when
                        trimming alignments with Trimal. Range: [0 - 1].
  --trimal_seqoverlap TRIMAL_SEQOVERLAP
                        Minimum percentage of "good positions" that a sequence
                        must have in order to be conserved when trimming
                        alignments with Trimal. Range: [0 - 100].
  --trimal_w TRIMAL_W   (half) Window size, score of position i is the average
                        of the window (i - n) to (i + n), when trimming
                        alignments with Trimal.
  --trimal_gw TRIMAL_GW
                        (half) Window size only applies to statistics/methods
                        based on gaps, when trimming alignments with Trimal.
  --trimal_sw TRIMAL_SW
                        (half) Window size only applies to statistics/methods
                        based on similarity, when trimming alignments with
                        Trimal.
  --no_cleaning         Do not clean alignments using TAPER. Default is: False
  --cleaning_cutoff CLEANING_CUTOFF
                        Cutoff value to pass to TAPER. Lower will perform more
                        aggressive cleaning. Default is: 3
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
usage: paragone qc_trees_and_extract_fasta [-h]
                                           [--mask_tips_alignment_file_suffix MASK_TIPS_ALIGNMENT_FILE_SUFFIX]
                                           [--min_tips MIN_TIPS]
                                           [--treeshrink_q_value TREESHRINK_Q_VALUE]
                                           [--cut_deep_paralogs_internal_branch_length_cutoff CUT_DEEP_PARALOGS_INTERNAL_BRANCH_LENGTH_CUTOFF]
                                           [--run_profiler]
                                           mask_tips_alignment_directory

positional arguments:
  mask_tips_alignment_directory
                        directory containing original fasta alignment files

options:
  -h, --help            show this help message and exit
  --mask_tips_alignment_file_suffix MASK_TIPS_ALIGNMENT_FILE_SUFFIX
                        Suffix for alignment files. Default is: .fasta
  --min_tips MIN_TIPS   The minimum number of tips in a tree after
                        trimming/masking tips or pruning deep paralogs; if
                        below this value, no output tree is written. Default
                        is: 4
  --treeshrink_q_value TREESHRINK_Q_VALUE
                        q value for TreeShrink; the quantile(s) to set
                        threshold. Default is: 0.05
  --cut_deep_paralogs_internal_branch_length_cutoff CUT_DEEP_PARALOGS_INTERNAL_BRANCH_LENGTH_CUTOFF
                        Internal branch length cutoff cutting tree. Default
                        is: 0.3
  --run_profiler        If supplied, run the subcommand using cProfile. Saves
                        a *.csv file of results
```

## 4.0 **`paragone align_selected_and_tree`**

```
usage: paragone align_selected_and_tree [-h] [--pool POOL] [--threads THREADS]
                                        [--use_clustal]
                                        [--mafft_algorithm MAFFT_ALGORITHM]
                                        [--no_trimming]
                                        [--trimal_terminalonly_off]
                                        [--trimal_gapthreshold TRIMAL_GAPTHRESHOLD]
                                        [--trimal_simthreshold TRIMAL_SIMTHRESHOLD]
                                        [--trimal_cons TRIMAL_CONS]
                                        [--trimal_nogaps] [--trimal_noallgaps]
                                        [--trimal_gappyout | --trimal_strict | --trimal_strictplus | --trimal_automated1]
                                        [--trimal_block TRIMAL_BLOCK]
                                        [--trimal_resoverlap TRIMAL_RESOVERLAP]
                                        [--trimal_seqoverlap TRIMAL_SEQOVERLAP]
                                        [--trimal_w TRIMAL_W]
                                        [--trimal_gw TRIMAL_GW]
                                        [--trimal_sw TRIMAL_SW]
                                        [--generate_bootstraps]
                                        [--use_fasttree] [--run_profiler]
                                        qc_alignment_directory

positional arguments:
  qc_alignment_directory
                        directory containing quality controlled alignment
                        files

options:
  -h, --help            show this help message and exit
  --pool POOL           Number of alignments/trees to run concurrently.
                        Default is: 1
  --threads THREADS     Number of threads to use for each concurrent
                        alignment/tree. Default is: 1
  --use_clustal         If specified, alignments are performed using Clustal
                        Omega rather than MAFFT. If the flag "--
                        mafft_adjustdirection" is also provided, alignments
                        are performed with MAFFT first, followed by
                        realignment using with Clustal Omega. Default is:
                        False
  --mafft_algorithm MAFFT_ALGORITHM
                        Algorithm to use for MAFFT alignments. Default is:
                        auto
  --no_trimming         Do not trim alignments using Trimal. Default is: False
  --trimal_terminalonly_off
                        Consider all alignment positions when trimming using
                        Trimal, rather than only terminal columns. Default is:
                        False
  --trimal_gapthreshold TRIMAL_GAPTHRESHOLD
                        1 - (fraction of sequences with a gap allowed) when
                        trimming alignments with Trimal. Range: [0 - 1].
                        Default is: 0.12
  --trimal_simthreshold TRIMAL_SIMTHRESHOLD
                        Trimal minimum average similarity allowed when
                        trimming alignments with Trimal. Range: [0 - 1]
  --trimal_cons TRIMAL_CONS
                        Minimum percentage of positions in the original
                        alignment to conserve when trimming alignments with
                        Trimal. Range: [0 - 100].
  --trimal_nogaps       Remove all positions with gaps in the alignment when
                        trimming. Default is: False
  --trimal_noallgaps    Remove columns composed only by gaps when trimming
                        alignments. Default is: False
  --trimal_gappyout     When trimming alignments with Trimal, use the
                        automated selection on "gappyout" mode. This method
                        only uses information based on gaps distribution
  --trimal_strict       When trimming alignments with Trimal, use the
                        automated selection on "strict" mode.
  --trimal_strictplus   When trimming alignments with Trimal, use the
                        automated selection on "strictplus" mode.
  --trimal_automated1   When trimming alignments with Trimal,use a heuristic
                        selection of the automatic method based on similarity
                        statistics.
  --trimal_block TRIMAL_BLOCK
                        Minimum column block size to be kept in the trimmed
                        alignment. Available with manual and automatic
                        (gappyout) methods when trimming alignments with
                        Trimal.
  --trimal_resoverlap TRIMAL_RESOVERLAP
                        Minimum overlap of a positions with other positions in
                        the column to be considered a "good position" when
                        trimming alignments with Trimal. Range: [0 - 1].
  --trimal_seqoverlap TRIMAL_SEQOVERLAP
                        Minimum percentage of "good positions" that a sequence
                        must have in order to be conserved when trimming
                        alignments with Trimal. Range: [0 - 100].
  --trimal_w TRIMAL_W   (half) Window size, score of position i is the average
                        of the window (i - n) to (i + n), when trimming
                        alignments with Trimal.
  --trimal_gw TRIMAL_GW
                        (half) Window size only applies to statistics/methods
                        based on gaps, when trimming alignments with Trimal.
  --trimal_sw TRIMAL_SW
                        (half) Window size only applies to statistics/methods
                        based on similarity, when trimming alignments with
                        Trimal.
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
                               [--mo_algorithm_paragone]
                               [--minimum_taxa MINIMUM_TAXA]
                               [--ignore_1to1_orthologs] [--run_profiler]
                               [--debug]

options:
  -h, --help            show this help message and exit
  --mo                  Run the Monophyletic Outgroups (MO) algorithm
  --mi                  Run the Maximum Inclusion (MI) algorithm
  --rt                  Run the RooTed ingroups (RT) algorithm
  --mo_algorithm_paragone
                        If pruning trees using the MO algorithm, use an
                        updated ParaGone implementation rather than the
                        original Yang and Smith 2014 implementation. Default
                        is: False
  --minimum_taxa MINIMUM_TAXA
                        Minimum number of taxa required. Default is: 4
  --ignore_1to1_orthologs
                        Do not output 1to1 orthologs, i.e. trees with no
                        paralogs. Default is: False
  --run_profiler        If supplied, run the subcommand using cProfile. Saves
                        a *.csv file of results
  --debug               If supplied, log additional information when running
                        the subcommand. This can make the log files much
                        larger.
```

**Additional information:**

**`--mo_algorithm_paragone`**. By default, ParaGone resolves paralogy in gene trees using the MO algorithm as implemented by Yang and Smith (2014). When the flag `--mo_algorithm_paragone` is supplied, ParaGone uses an alternative MO algorithm, which simply searches trees rooted with a monophyletic outgroup for the largest ingroup clade with non-repeating taxon names.  


## 6.0 **`paragone final_alignments`**

```
usage: paragone final_alignments [-h] [--mo] [--mi] [--rt] [--pool POOL]
                                 [--threads THREADS] [--use_clustal]
                                 [--mafft_algorithm MAFFT_ALGORITHM]
                                 [--no_trimming] [--trimal_terminalonly_off]
                                 [--trimal_gapthreshold TRIMAL_GAPTHRESHOLD]
                                 [--trimal_simthreshold TRIMAL_SIMTHRESHOLD]
                                 [--trimal_cons TRIMAL_CONS] [--trimal_nogaps]
                                 [--trimal_noallgaps]
                                 [--trimal_gappyout | --trimal_strict | --trimal_strictplus | --trimal_automated1]
                                 [--trimal_block TRIMAL_BLOCK]
                                 [--trimal_resoverlap TRIMAL_RESOVERLAP]
                                 [--trimal_seqoverlap TRIMAL_SEQOVERLAP]
                                 [--trimal_w TRIMAL_W] [--trimal_gw TRIMAL_GW]
                                 [--trimal_sw TRIMAL_SW] [--run_profiler]
                                 [--keep_intermediate_files]

options:
  -h, --help            show this help message and exit
  --mo                  Run the Monophyletic Outgroups (MO) algorithm
  --mi                  Run the Maximum Inclusion (MI) algorithm
  --rt                  Run the RooTed ingroups (RT) algorithm
  --pool POOL           Number of alignments to run concurrently. Default is:
                        1
  --threads THREADS     Number of threads to use for each concurrent
                        alignment. Default is: 1
  --use_clustal         If specified, alignments are performed using Clustal
                        Omega rather than MAFFT. If the flag "--
                        mafft_adjustdirection" is also provided, alignments
                        are performed with MAFFT first, followed by
                        realignment using with Clustal Omega. Default is:
                        False
  --mafft_algorithm MAFFT_ALGORITHM
                        Algorithm to use for MAFFT alignments. Default is:
                        auto
  --no_trimming         Do not trim alignments using Trimal. Default is: False
  --trimal_terminalonly_off
                        Consider all alignment positions when trimming using
                        Trimal, rather than only terminal columns. Default is:
                        False
  --trimal_gapthreshold TRIMAL_GAPTHRESHOLD
                        1 - (fraction of sequences with a gap allowed) when
                        trimming alignments with Trimal. Range: [0 - 1].
                        Default is: 0.12
  --trimal_simthreshold TRIMAL_SIMTHRESHOLD
                        Trimal minimum average similarity allowed when
                        trimming alignments with Trimal. Range: [0 - 1]
  --trimal_cons TRIMAL_CONS
                        Minimum percentage of positions in the original
                        alignment to conserve when trimming alignments with
                        Trimal. Range: [0 - 100].
  --trimal_nogaps       Remove all positions with gaps in the alignment when
                        trimming. Default is: False
  --trimal_noallgaps    Remove columns composed only by gaps when trimming
                        alignments. Default is: False
  --trimal_gappyout     When trimming alignments with Trimal, use the
                        automated selection on "gappyout" mode. This method
                        only uses information based on gaps distribution
  --trimal_strict       When trimming alignments with Trimal, use the
                        automated selection on "strict" mode.
  --trimal_strictplus   When trimming alignments with Trimal, use the
                        automated selection on "strictplus" mode.
  --trimal_automated1   When trimming alignments with Trimal,use a heuristic
                        selection of the automatic method based on similarity
                        statistics.
  --trimal_block TRIMAL_BLOCK
                        Minimum column block size to be kept in the trimmed
                        alignment. Available with manual and automatic
                        (gappyout) methods when trimming alignments with
                        Trimal.
  --trimal_resoverlap TRIMAL_RESOVERLAP
                        Minimum overlap of a positions with other positions in
                        the column to be considered a "good position" when
                        trimming alignments with Trimal. Range: [0 - 1].
  --trimal_seqoverlap TRIMAL_SEQOVERLAP
                        Minimum percentage of "good positions" that a sequence
                        must have in order to be conserved when trimming
                        alignments with Trimal. Range: [0 - 100].
  --trimal_w TRIMAL_W   (half) Window size, score of position i is the average
                        of the window (i - n) to (i + n), when trimming
                        alignments with Trimal.
  --trimal_gw TRIMAL_GW
                        (half) Window size only applies to statistics/methods
                        based on gaps, when trimming alignments with Trimal.
  --trimal_sw TRIMAL_SW
                        (half) Window size only applies to statistics/methods
                        based on similarity, when trimming alignments with
                        Trimal.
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
                              [--use_clustal]
                              [--mafft_algorithm MAFFT_ALGORITHM]
                              [--no_trimming] [--trimal_terminalonly_off]
                              [--trimal_gapthreshold TRIMAL_GAPTHRESHOLD]
                              [--trimal_simthreshold TRIMAL_SIMTHRESHOLD]
                              [--trimal_cons TRIMAL_CONS] [--trimal_nogaps]
                              [--trimal_noallgaps]
                              [--trimal_gappyout | --trimal_strict | --trimal_strictplus | --trimal_automated1]
                              [--trimal_block TRIMAL_BLOCK]
                              [--trimal_resoverlap TRIMAL_RESOVERLAP]
                              [--trimal_seqoverlap TRIMAL_SEQOVERLAP]
                              [--trimal_w TRIMAL_W] [--trimal_gw TRIMAL_GW]
                              [--trimal_sw TRIMAL_SW]
                              [--mafft_adjustdirection] [--no_cleaning]
                              [--cleaning_cutoff CLEANING_CUTOFF]
                              [--generate_bootstraps] [--use_fasttree]
                              [--run_profiler] [--min_tips MIN_TIPS]
                              [--treeshrink_q_value TREESHRINK_Q_VALUE]
                              [--cut_deep_paralogs_internal_branch_length_cutoff CUT_DEEP_PARALOGS_INTERNAL_BRANCH_LENGTH_CUTOFF]
                              [--mo] [--mi] [--rt] [--mo_algorithm_paragone]
                              [--minimum_taxa MINIMUM_TAXA]
                              [--ignore_1to1_orthologs]
                              [--keep_intermediate_files] [--debug]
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
  --use_clustal         If specified, alignments are performed using Clustal
                        Omega rather than MAFFT. If the flag "--
                        mafft_adjustdirection" is also provided, alignments
                        are performed with MAFFT first, followed by
                        realignment using with Clustal Omega. Default is:
                        False
  --mafft_algorithm MAFFT_ALGORITHM
                        Algorithm to use for MAFFT alignments. Default is:
                        auto
  --no_trimming         Do not trim alignments using Trimal. Default is: False
  --trimal_terminalonly_off
                        Consider all alignment positions when trimming using
                        Trimal, rather than only terminal columns. Default is:
                        False
  --trimal_gapthreshold TRIMAL_GAPTHRESHOLD
                        1 - (fraction of sequences with a gap allowed) when
                        trimming alignments with Trimal. Range: [0 - 1].
                        Default is: 0.12
  --trimal_simthreshold TRIMAL_SIMTHRESHOLD
                        Trimal minimum average similarity allowed when
                        trimming alignments with Trimal. Range: [0 - 1]
  --trimal_cons TRIMAL_CONS
                        Minimum percentage of positions in the original
                        alignment to conserve when trimming alignments with
                        Trimal. Range: [0 - 100].
  --trimal_nogaps       Remove all positions with gaps in the alignment when
                        trimming. Default is: False
  --trimal_noallgaps    Remove columns composed only by gaps when trimming
                        alignments. Default is: False
  --trimal_gappyout     When trimming alignments with Trimal, use the
                        automated selection on "gappyout" mode. This method
                        only uses information based on gaps distribution
  --trimal_strict       When trimming alignments with Trimal, use the
                        automated selection on "strict" mode.
  --trimal_strictplus   When trimming alignments with Trimal, use the
                        automated selection on "strictplus" mode.
  --trimal_automated1   When trimming alignments with Trimal,use a heuristic
                        selection of the automatic method based on similarity
                        statistics.
  --trimal_block TRIMAL_BLOCK
                        Minimum column block size to be kept in the trimmed
                        alignment. Available with manual and automatic
                        (gappyout) methods when trimming alignments with
                        Trimal.
  --trimal_resoverlap TRIMAL_RESOVERLAP
                        Minimum overlap of a positions with other positions in
                        the column to be considered a "good position" when
                        trimming alignments with Trimal. Range: [0 - 1].
  --trimal_seqoverlap TRIMAL_SEQOVERLAP
                        Minimum percentage of "good positions" that a sequence
                        must have in order to be conserved when trimming
                        alignments with Trimal. Range: [0 - 100].
  --trimal_w TRIMAL_W   (half) Window size, score of position i is the average
                        of the window (i - n) to (i + n), when trimming
                        alignments with Trimal.
  --trimal_gw TRIMAL_GW
                        (half) Window size only applies to statistics/methods
                        based on gaps, when trimming alignments with Trimal.
  --trimal_sw TRIMAL_SW
                        (half) Window size only applies to statistics/methods
                        based on similarity, when trimming alignments with
                        Trimal.
  --mafft_adjustdirection
                        Allow MAFFT to generate reverse complement sequences,
                        as necessary, and align them together with the
                        remaining sequences. Note that the first sequence is
                        assumed to be in the correct orientation. Default is:
                        False
  --no_cleaning         Do not clean alignments using TAPER. Default is: False
  --cleaning_cutoff CLEANING_CUTOFF
                        Cutoff value to pass to TAPER. Lower will perform more
                        aggressive cleaning. Default is: 3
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
  --treeshrink_q_value TREESHRINK_Q_VALUE
                        q value for TreeShrink; the quantile(s) to set
                        threshold. Default is: 0.05
  --cut_deep_paralogs_internal_branch_length_cutoff CUT_DEEP_PARALOGS_INTERNAL_BRANCH_LENGTH_CUTOFF
                        Internal branch length cutoff cutting tree. Default
                        is: 0.3
  --mo                  Run the Monophyletic Outgroups (MO) algorithm
  --mi                  Run the Maximum Inclusion (MI) algorithm
  --rt                  Run the RooTed ingroups (RT) algorithm
  --mo_algorithm_paragone
                        If pruning trees using the MO algorithm, use an
                        updated ParaGone implementation rather than the
                        original Yang and Smith 2014 implementation. Default
                        is: False
  --minimum_taxa MINIMUM_TAXA
                        Minimum number of taxa required. Default is: 4
  --ignore_1to1_orthologs
                        Output 1to1 orthologs, i.e. trees with no paralogs.
                        Default is: False
  --keep_intermediate_files
                        Keep all intermediate files and folders. Default is:
                        False
  --debug               If supplied, log additional information when running
                        the subcommand. This can make the log files much
                        larger.
```


## 8.0 **`paragone delete_intermediate_files`**

```
usage: paragone delete_intermediate_files [-h] [--run_profiler]

options:
  -h, --help      show this help message and exit
  --run_profiler  If supplied, run the subcommand using cProfile. Saves a
                  *.csv file of results
```