*Documentation current for ParaGone version 1.1.0*

---

- [1.0 **`paragone check_and_align`**](#10-check_and_align-assemble)
  * [Working Directory](#working-directory)
  * [00_logs_and_reports](#00_logs_and_reports)
  * [00_logs_and_reports -> logs](#00_logs_and_reports---logs)
  * [00_logs_and_reports -> reports](#00_logs_and_reports---reports)
  * [01_input_paralog_fasta_with_sanitised_filenames](#01_input_paralog_fasta_with_sanitised_filenames)
  * [02_alignments](#02_alignments)
  * [02_alignments_clustal](#02_alignments_clustal)
  * [03_alignments_trimmed](#03_alignments_trimmed)
  * [04_alignments_trimmed_cleaned](#04_alignments_trimmed_cleaned)
  * [04_alignments_cleaned](#04_alignments_cleaned)
- [2.0 **`paragone alignment_to_tree`**](#20-paragone-alignment_to_tree)
  * [00_logs_and_reports -> logs](#00_logs_and_reports---logs)
  * [00_logs_and_reports -> reports](#00_logs_and_reports---reports)
  * [05_trees_pre_quality_control](#05_trees_pre_quality_control)
- [3.0 **`paragone qc_trees_and_extract_fasta`**](#30-paragone-qc_trees_and_extract_fasta)
  * [00_logs_and_reports -> logs](#00_logs_and_reports---logs)
  * [00_logs_and_reports -> reports](#00_logs_and_reports---reports)
  * [06_trees_trimmed](#06_trees_trimmed)
  * [07_trees_trimmed_masked](#07_trees_trimmed_masked)
  * [08_trees_trimmed_masked_cut](#08_trees_trimmed_masked_cut)
  * [09_sequences_from_qc_trees](#09_sequences_from_qc_trees)
- [4.0 **`paragone align_selected_and_tree`**](#40-paragone-align_selected_and_tree)
  * [00_logs_and_reports -> reports](#00_logs_and_reports---reports)
  * [10_sequences_from_qc_outgroups_added](#10_sequences_from_qc_outgroups_added)
  * [11_pre_paralog_resolution_alignments](#11_pre_paralog_resolution_alignments)
  * [12_pre_paralog_resolution_alignments_trimmed](#12_pre_paralog_resolution_alignments_trimmed)
  * [13_pre_paralog_resolution_trees](#13_pre_paralog_resolution_trees)
- [5.0 **`paragone prune_paralogs`**](#50-paragone-prune_paralogs)
  * [00_logs_and_reports -> logs](#00_logs_and_reports---logs)
  * [00_logs_and_reports -> reports](#00_logs_and_reports---reports)
  * [14_pruned_MO](#14_pruned_MO)
  * [15_pruned_MI](#15_pruned_MI)
  * [16_pruned_RT](#16_pruned_RT)
- [6.0 **`paragone final_alignments`**](#60-paragone-final_alignments)
  * [00_logs_and_reports -> logs](#00_logs_and_reports---logs)
  * [00_logs_and_reports -> reports](#00_logs_and_reports---reports)
  * [17_selected_sequences_MO](#17_selected_sequences_MO)
  * [18_selected_sequences_MI](#18_selected_sequences_MI)
  * [19_selected_sequences_RT](#19_selected_sequences_RT)
  * [20_MO_stripped_names](#20_MO_stripped_names)
  * [21_MI_stripped_names](#21_MI_stripped_names)
  * [22_RT_stripped_names](#22_RT_stripped_names)
  * [23_MO_final_alignments](#23_MO_final_alignments)
  * [24_MI_final_alignments](#24_MI_final_alignments)
  * [25_RT_final_alignments](#25_RT_final_alignments)
  * [26_MO_final_alignments_trimmed](#26_MO_final_alignments_trimmed)
  * [27_MI_final_alignments_trimmed](#27_MI_final_alignments_trimmed)
  * [28_RT_final_alignments_trimmed](#28_RT_final_alignments_trimmed)


## 1.0 `paragone check_and_align`

### Working Directory
The name of the directory the command `paragone check_and_align` was launched from.

- **`external_outgroups_sanitised.fasta`**. An external outgroups fasta file with any dots/periods (".") in the gene name component of the sequence fasta headers are replaced with underscores ("_"). This file is only present if an external outgroups fasta file was provided using the parameter `--external_outgroups_file`. 
 

### 00_logs_and_reports

A directory containing subfolders with report and log files


### 00_logs_and_reports -> logs

A directory containing log files. All log files for each step of the pipeline are written to this directory.

- **`check_and_align_<date_time>.log`**. The log file produced by the `check_and_align` subcommand.


### 00_logs_and_reports -> reports

A directory containing report files in tab-separated-values (`*.tsv`) format. All report files for each step of the pipeline are written to this directory.

- **`outgroup_coverage_report.tsv`**. Lists 'internal' and 'external' outgroup coverage for each gene.
- **`outgroup_taxon_list.tsv`**. Lists which taxon names correspond to 'internal' and 'external' outgroups. 


### 01_input_paralog_fasta_with_sanitised_filenames

A directory containing a multi-fasta file for each gene; these are the same as the input files, except that any dots/periods (".") in the gene name component of the filename are replaced with underscores ("_").

- **`<gene_name>.fasta`**. A fasta file containing paralog sequences.


### 02_alignments

A directory containing alignments for each gene. By default, alignments are performed with mafft using the flag `--auto` to choose the appropriate algorithm, and/or Clustal Omega. 

- **`<gene_name>.aln.fasta`**. A fasta file containing aligned sequences.


### 02_alignments_clustal

A directory containing alignments for each gene. 

Note: this folder is only present if the flag `--use_clustal` was supplied to the `check_and_align` subcommand.

- **`<gene_name>.aln.fasta`**. A fasta file containing aligned sequences.


### 03_alignments_trimmed

A directory containing trimmed alignments for each gene. By default, trimming is performed using `trimAl` with the settings `-gapthreshold 0.12 -terminalonly -gw 1`. 

Note: this folder is only present if the flag `--no_trimming` was _not_ supplied to the `check_and_align` subcommand.

- **`<gene_name>.aln.trimmed.fasta`**. A fasta file containing aligned, trimmed sequences. 


### 04_alignments_trimmed_cleaned

A directory containing trimmed, cleaned alignments for each gene. Cleaning is performed using `TAPER` with default settings. 

Note: this folder is only present if the flags `--no_cleaning` and `no_trimming` were _not_ supplied to the `check_and_align` subcommand.

- **`<gene_name>.aln.trimmed.cleaned.fasta`**. A fasta file containing aligned, trimmed, cleaned sequences.


### 04_alignments_cleaned

A directory containing cleaned alignments for each gene. 

Note: this folder is only present if the flag `--no_trimming` _was_ supplied to the `check_and_align` subcommand, but the flag `--no_cleaning` was _not_.

- **`<gene_name>.aln.cleaned.fasta`**. A fasta file containing aligned, cleaned sequences.


## 2.0 `paragone alignment_to_tree`

### 00_logs_and_reports -> logs

- **`alignment_to_tree_<date_time>.log`**. The log file produced by the `alignment_to_tree` subcommand.

### 05_trees_pre_quality_control

A directory containing tree files in Newick format, derived from trimmed and quality-controlled alignments. 

By default, trees are generated using IQTree with the settings `-m GTR+G`. If the flag `--generate_bootstraps` was provided, bootstraps are calculated with the options `-m GTR+G -bb 1000 -bnni`. Alternatively, if the pipeline parameter `--use_fasttree` is provided, trees will be generated using FastTreeMP; if the pipeline parameter `--generate_bootstraps` was provided, bootstraps are calculated using the SH test.

- **`<gene_name>.aln.trimmed.cleaned.fasta.treefile`**. A tree file in Newick format.


## 3.0 `paragone qc_trees_and_extract_fasta`

### 00_logs_and_reports -> logs

- **`qc_trees_and_extract_fasta<date_time>.log`**. The log file produced by the `qc_trees_and_extract_fasta` subcommand.


### 00_logs_and_reports -> reports

- **`trees_trimmed_report.tsv`**. Lists long tips removed via TreeShrink for each tree.
- **`trees_trimmed_masked_report.tsv`**. Lists monophyletic tips removed ('masked') for each tree.
- **`trees_trimmed_masked_cut_report.tsv`**. Lists subtrees produced after cutting of putative deep paralogs for each tree. 


### 06_trees_trimmed

A directory containing tree files in Newick format, with long tips removed using (TreeShrink)[https://github.com/uym2/TreeShrink].

- **`<gene_name>.aln.trimmed.cleaned.fasta.treefile.tt`**. A tree file in Newick format.


### 07_trees_trimmed_masked

A directory containing tree files where close alleles from same sample have been removed. This process is intended to remove all but one of multiple tips from the same sample, i.e. not deep paralogs but two alleles or paralogs that are very close together. The tip that has the most unambiguous, well-aligned characters in the QC'd alignment is kept.

- **`<gene_name>.aln.trimmed.cleaned.fasta.treefile.mm`**. A tree file in Newick format.


### 08_trees_trimmed_masked_cut

A directory containing tree files with deep paralogs removed, by cutting long internal branches above a given length (default is 0.3, user configurable with the `--cut_deep_paralogs_internal_branch_length_cutoff <float>` parameter). Only trees with a minimum number of taxa after pruning are retained (default value 4, user configurable with the parameter `--min_tips <int>`.

- **`<gene_name>_1.subtree`**. A tree file in Newick format.


### 09_sequences_from_qc_trees

A directory containing fasta files of alignments of sequences present in the final, QC'd trees from the previous step.

- **`<gene_name>_1.selected.fasta`**. An alignment in fasta format.


## 4.0 `paragone align_selected_and_tree`

### 00_logs_and_reports -> reports

- **`per_locus_paralogy_report_post_tree_qc.tsv`**. Lists putative paralogs in QC'd trees prior to paralog resolution, on a per-tree basis.
- **`per_taxon_paralogy_report_post_tree_qc.tsv`**. Lists putative paralogs in QC'd trees prior to paralog resolution, on a per-taxon basis.


### 10_sequences_from_qc_outgroups_added

A directory containing fasta files of sequences present in the final, QC'd trees from folder `09_sequences_from_qc_trees`, with any 'internal' or 'external' outgroup sequences added.

- **`<gene_name>_1.outgroup_added.fasta`**. A file of sequences in fasta format.


### 11_pre_paralog_resolution_alignments

A directory containing alignments from sequence files in folder `10_sequences_from_qc_outgroups_added`.

- **`<gene_name>_1.outgroup_added.aln.fasta`**. A file of aligned sequences in fasta format.


### 12_pre_paralog_resolution_alignments_trimmed

A directory containing trimmed alignments from alignments in folder `11_pre_paralog_resolution_alignments`.

- **`<gene_name>_1.outgroup_added.aln.trimmed.fasta`**. A file of aligned, trimmed sequences in fasta format.


### 13_pre_paralog_resolution_trees

A directory containing tree files in Newick format, derived from alignments in folder `12_pre_paralog_resolution_alignments_trimmed`. 

By default, trees are generated using IQTree with the settings `-m GTR+G`. If the flag `--generate_bootstraps` was provided, bootstraps are calculated with the options `-m GTR+G -bb 1000 -bnni`. Alternatively, if the pipeline parameter `--use_fasttree` is provided, trees will be generated using FastTreeMP; if the pipeline parameter `--generate_bootstraps` was provided, bootstraps are calculated using the SH test.

- **`<gene_name>_1.outgroup_added.aln.trimmed.fasta.treefile`**. A tree file in Newick format.


## 5.0 `paragone prune_paralogs`

### 00_logs_and_reports -> logs

- **`prune_paralogs_<date_time>.log`**. The log file produced by the `prune_paralogs` subcommand.

### 00_logs_and_reports -> reports

- **`MO_report.tsv`**. Details of paralogy resolution results using the Monophyletic Outgroup (MO) algorithm, on a per-tree basis.
- **`MI_report.tsv`**. Details of paralogy resolution results using the Maximum Inclusion (MI) algorithm, on a per-tree basis.
- **`RT_report.tsv`**. Details of paralogy resolution results using the RooTed ingroups (RT) algorithm, on a per-tree basis.


### 14_pruned_MO

A directory containing tree files in Newick format, derived from trees in folder `13_pre_paralog_resolution_trees` that have been processed using the Monophyletic Outgroup (MO) algorithm.

- **`<gene_name>_1.reroot`**. A tree file in Newick format, rooted with monophyletic outgroup sequences. Only present when all outgroup sequences formed a monophyletic clade in the input tree.
- **`<gene_name>_1.1to1ortho.tre`**. A tree file in Newick format. Only present when no duplicated taxon names (i.e., putative paralogs) where present in the input tree.
- **`<gene_name>_1.ortho.tre`**. A tree file in Newick format. Output of paralogy resolutions using the MO algorithm.


### 15_pruned_MI

A directory containing tree files in Newick format, derived from trees in folder `13_pre_paralog_resolution_trees` that have been processed using the Maximum Inclusion (MI) algorithm.

- **`<gene_name>_1.MIortho1.tre`**. A tree file in Newick format. The first subtree (potentially of multiple subtrees) output by the MI algorithm.
- **`<gene_name>_1.MIortho2.tre`**. A tree file in Newick format. The second subtree (potentially of multiple subtrees) output by the MI algorithm.
- **`<gene_name>_1.1to1ortho.tre`**. A tree file in Newick format. Only present when no duplicated taxon names (i.e., putative paralogs) where present in the input tree


### 16_pruned_RT

A directory containing tree files in Newick format, derived from trees in folder `13_pre_paralog_resolution_trees` that have been processed using the RooTed ingroups (RT) algorithm.

- **`<gene_name>_1.inclade1`**. A tree file in Newick format, produced by iteratively searching for the subtree with the highest number of ingroup taxa, and cutting it out as a rooted tree based on the position of one or more of the defined outgroup taxa.
- **`<gene_name>_1.inclade1.ortho1.tre`**. A tree file in Newick format, produced by examining the `inclade` subtrees described above, and inferring gene duplications from root to tips. When duplicated taxa are found between two child clades at a bifurcating node, the clade containing the smaller number of taxa is cut off.


## 6.0 `paragone final_alignments`

### 00_logs_and_reports -> logs

- **`strip_names_and_align_<date_time>.log`**. The log file produced by the `final_alignments` subcommand.

### 00_logs_and_reports -> reports

- **`fasta_from_tree_mo_report.tsv`**. Lists the number of sequences in the trees output by the MO algorithm and the number of sequences in the alignment corresponding to the full tree prior to paralogy resolution. 
- **`fasta_from_tree_mi_report.tsv`**. Lists the number of sequences in the trees output by the MI algorithm and the number of sequences in the alignment corresponding to the full tree prior to paralogy resolution. 
- **`fasta_from_tree_rt_report.tsv`**. Lists the number of sequences in the trees output by the RT algorithm and the number of sequences in the alignment corresponding to the full tree prior to paralogy resolution. 

### 17_selected_sequences_MO

A directory containing fasta files of alignments corresponding to sequences present in tree files output by the MO algorithm.

- **`<gene_name>_1.*.selected.fasta`**.  A file of aligned sequences in fasta format.


### 18_selected_sequences_MI

A directory containing fasta files of alignments corresponding to sequences present in tree files output by the MI algorithm.

- **`<gene_name>_1.*.selected.fasta`**.  A file of aligned sequences in fasta format.


### 19_selected_sequences_RT

A directory containing fasta files of alignments corresponding to sequences present in tree files output by the RT algorithm.

- **`<gene_name>_1.*.selected.fasta`**.  A file of aligned sequences in fasta format.


### 20_MO_stripped_names

A directory containing fasta files of alignments corresponding to sequences present in tree files output by the MO algorithm, with sequences names stripped and suitable for concatenation.

- **`<gene_name>_1.*.selected_stripped.fasta`**.  A file of aligned sequences in fasta format.


### 21_MI_stripped_names

A directory containing fasta files of alignments corresponding to sequences present in tree files output by the MI algorithm, with sequences names stripped and suitable for concatenation.

- **`<gene_name>_1.*.selected_stripped.fasta`**.  A file of aligned sequences in fasta format.


### 22_RT_stripped_names

A directory containing fasta files of alignments corresponding to sequences present in tree files output by the RT algorithm, with sequences names stripped and suitable for concatenation.

- **`<gene_name>_1.*.selected_stripped.fasta`**.  A file of aligned sequences in fasta format.


### 23_MO_final_alignments

A directory containing fasta files of re-aligned sequences from MO alignments from the previous step.

- **`<gene_name>_1.*.selected_stripped.aln.fasta`**.  A file of aligned sequences in fasta format.


### 24_MI_final_alignments

A directory containing fasta files of re-aligned sequences from MI alignments from the previous step.

- **`<gene_name>_1.*.selected_stripped.aln.fasta`**.  A file of aligned sequences in fasta format.


### 25_RT_final_alignments

A directory containing fasta files of re-aligned sequences from RT alignments from the previous step.

- **`<gene_name>_1.*.selected_stripped.aln.fasta`**.  A file of aligned sequences in fasta format.


### 26_MO_final_alignments_trimmed

A directory containing fasta files of re-aligned sequences from MO alignments, trimmed with Trimal.

- **`<gene_name>_1.*.selected_stripped.aln.trimmed.fasta`**.  A file of aligned, trimmed sequences in fasta format.


### 27_MI_final_alignments_trimmed

A directory containing fasta files of re-aligned sequences from MI alignments, trimmed with Trimal.

- **`<gene_name>_1.*.selected_stripped.aln.trimmed.fasta`**.  A file of aligned, trimmed sequences in fasta format.


### 28_RT_final_alignments_trimmed

A directory containing fasta files of re-aligned sequences from RT alignments, trimmed with Trimal.

- **`<gene_name>_1.*.selected_stripped.aln.trimmed.fasta`**.  A file of aligned, trimmed sequences in fasta format.

