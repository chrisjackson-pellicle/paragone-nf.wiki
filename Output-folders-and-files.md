Your top-level results folder will be called `results`, unless you provided an alternative name via the `--outdir <directory_name>` option. It will contain a number of subfolders, which are described below.

- **`01_alignments`**

  Contains `fasta` files of untrimmed and trimmed alignments for your paralog fasta files and outgroups. Alignments are performed with [mafft][5] or and/or [Clustal Omega][6]. Trimming is performed using [trimal][1] using the settings `-gapthreshold 0.12 -terminalonly -gw 1`. 

- **`02_alignments_hmmcleaned`**

  Contains `fasta` files of trimmed alignments that have been cleaned using [HmmCleaner][2] with default settings.


- **`03_tree_files`**

  Contains tree files in newick format, derived from trimmed and QC'd alignments. Trees are generated using [IQTree][3] with the settings `-m GTR+G -bb 1000 -bnni`.

- **`04_trim_tips`**

  Contains tree files with long tips pruned out via the following processes:

  - Trim tips that > relative_cutoff and >10 times longer than sister branch 
  - Trim any tips that are > absolute_cutoff

  Default values for relative_cutoff and absolute_cutoff are 0.2 and 0.4, respectively. These values will be dataset specific and can be altered using the parameters `--process_04_trim_tips_relative_cutoff <float>` and `--process_04_trim_tips_absolute_cutoff <float>`.

- **`05_masked_tips`**

  Contains pruned tree files where close alleles from same sample have been removed. This process is intended to remove all but one of multiple terminals from the same sample, i.e. not deep paralogs but two alleles or paralogs that are very close together. The tip that has the most unambiguous, well-aligned characters in the trimmed alignment is kept.

- **`06_cut_internal_branches`**

  Contains tree files with deep paralogs removed, by cutting long internal branches above a given length (default is 0.3, user configurable with the `--process_06_branch_length_cutoff <float>` parameter. Only trees with a minimum number of taxa after pruning are retained (default value 3, user configurable with the parameter `--process_06_minimum_taxa <int>`. 

- **`07_selected_alignments`**

  Contains fasta files of alignments of sequences present in the final, QC'd trees from the previous step.

- **`08_outgroups added`**

  Contains fasta file of alignments from the previous step, with outgroup sequences added. If 'internal' outgroup taxa have been specified but some of these sequences have been removed by previous QC steps, these sequences are added back to the fasta file. 

- **`09_realigned`**

  Contains fasta files of re-aligned, re-trimmed sequences from the previous step.

- **`10_realigned_trees`**

  Contains tree files in newick format, derived from re-aligned, re-trimmed sequences from the previous step. Trees are generated using [IQTree][3] with the settings `-m GTR+G -bb 1000 -bnni`.

- **`11_prune_MO_trees`**, **`12_prune_RT_trees`**, **`13_prune_MI_trees`**

  Contains tree files for trees pruned using the MO, RT and MI methods, respectively. See the [Yang and Smith 2014 manuscript][4], Figure 1 for an explanation.

- **`14_selected_alignments_MO`**, **`15_selected_alignments_RT`**, **`16_selected_alignments_MI`**

  Contains fasta files of alignments corresponding to sequences present in tree files output by the MO, MI and RT methods, respectively.

- **`17_alignments_stripped_names_MO`**

  Contains fasta files of alignments corresponding to sequences present in tree files output by the MO method, with sequences names stripped and suitable for concatenation.

- **`18_alignments_stripped_names_MO_realigned`**

  Contains fasta files of re-aligned sequences from MO alignements from the previous step.

- **`19_alignments_stripped_names_RT`**

  Contains fasta files of alignments corresponding to sequences present in tree files output by the RT method, with sequences names stripped and suitable for concatenation.

- **`20_alignments_stripped_names_RT_realigned`**

  Contains fasta files of re-aligned sequences from RT alignements from the previous step.

- **`21_alignments_stripped_names_MI`**

  Contains fasta files of alignments corresponding to sequences present in tree files output by the MI method, with sequences names stripped and suitable for concatenation.

- **`22_alignments_stripped_names_MI_realigned`**

  Contains fasta files of re-aligned sequences from RT alignements from the previous step.

- **`in_and_outgroups_list.txt`**

  A text file containing a list of designated ingroup (`IN` in column 1) or outgroup (`OUT` in column 1) taxa, used by some of the paralogy resolution methods.

- **`outgroup_coverage_report.tsv`**

   A tab-separated-value file detailing outgroup coverage for each gene `fasta` file in your input directory. This file is produced by the first process in the pipeline; you can check this while the pipeline continues running to ensure you're happy with your outgroup selections, rather than waiting for the pipeline to complete. 

[1]: http://trimal.cgenomics.org/ "Link to trimal website"
[2]: https://bmcecolevol.biomedcentral.com/articles/10.1186/s12862-019-1350-2 "Link to HmmCleaner manuscript"
[3]: http://www.iqtree.org/ "Link to IQtree website"
[5]: https://mafft.cbrc.jp/alignment/software/ "Link to mafft website"
[6]: https://www.ebi.ac.uk/seqdb/confluence/display/JDSAT/Clustal+Omega+Help+and+Documentation "Link to Clustal Omega website"