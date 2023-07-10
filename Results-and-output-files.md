*Documentation current for ParaGone version 0.0.11rc [IN PROGRESS]*

---

- [1.0 `paragone check_and_align`](#10-check_and_align-assemble)
  * [Working Directory](#working-directory)
  * [00_logs_and_reports](#00_logs_and_reports)
  * [00_logs_and_reports -> logs](#00_logs_and_reports---logs)
  * [00_logs_and_reports -> reports](#00_logs_and_reports---reports)
  * [01_input_paralog_fasta_with_sanitised_filenames](#01_input_paralog_fasta_with_sanitised_filenames)
  * [02_alignments](#02_alignments)
  * [03_alignments_trimmed](#03_alignments_trimmed)
  * [04_alignments_trimmed_hmmcleaned](#04_alignments_trimmed_hmmcleaned)
  * [04_alignments_hmmcleaned](#04_alignments_hmmcleaned)
- [2.0 `paragone alignment_to_tree`](#20-paragone-alignment_to_tree)
  * [00_logs_and_reports -> logs](#00_logs_and_reports---logs)
  * [00_logs_and_reports -> reports](#00_logs_and_reports---reports)
  * [05_trees_pre_quality_control](#05_trees_pre_quality_control)
- [3.0 `paragone qc_trees_and_extract_fasta`](#20-paragone-qc_trees_and_extract_fasta)
  * [00_logs_and_reports -> logs](#00_logs_and_reports---logs)
  * [00_logs_and_reports -> reports](#00_logs_and_reports---reports)
  * [06_trees_trimmed](#06_trees_trimmed)
  * [07_trees_trimmed_masked](#07_trees_trimmed_masked)
  * [08_trees_trimmed_masked_cut](#08_trees_trimmed_masked_cut)
  * [09_alignments_from_qc_trees](#09_alignments_from_qc_trees)



## 1.0 `paragone check_and_align`

### Working Directory
The name of the directory the command `paragone check_and_align` was launched from.
 

### 00_logs_and_reports

A directory containing subfolders with report and log files


### 00_logs_and_reports -> logs

A directory containing log files. All log files for each step of the pipeline are written to this directory.

- **check_and_align_<date_time>.log**. The log file produced by the `check_and_align` subcommand.


### 00_logs_and_reports -> reports

A directory containing report files in tab-separated-values (`*.tsv`) format. All report files for each step of the pipeline are written to this directory.

- **outgroup_coverage_report.tsv**. Lists 'internal' and 'external' outgroup coverage for each gene.
- **outgroup_taxon_list.tsv**. Lists which taxon names correspond to 'internal' and 'external' outgroups 


### 01_input_paralog_fasta_with_sanitised_filenames

ToDo


### 02_alignments

ToDo


### 03_alignments_trimmed

ToDo


### 04_alignments_trimmed_hmmcleaned

ToDo

### 04_alignments_hmmcleaned

ToDo

## 2.0 `paragone alignment_to_tree`

### 05_trees_pre_quality_control

ToDo

## 3.0 `paragone qc_trees_and_extract_fasta`

### 06_trees_trimmed

### 07_trees_trimmed_masked

### 08_trees_trimmed_masked_cut

### 09_alignments_from_qc_trees

