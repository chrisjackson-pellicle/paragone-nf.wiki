Your top-level results folder will be called `results`, unless you provided an alternative name via the `--outdir <directory_name>` option. It will contain a number of subfolders, which are described below.

- **`01_batch_folders`**
    
  Contains a subfolder for each batch of input paralog fasta files. The number of fasta files in each batch subfolder is dictated by the pipeline parameter `--batch_size <int>`. The default batch size is 20.   

- **`02_alignments`**

  Contains a subfolder for each batch, with untrimmed and trimmed alignments for your paralog fasta files and outgroups. By default, alignments are performed with [mafft][5] using the flag `--auto` to choose the appropriate algorithm, and/or [Clustal Omega][6]. Alternatively, alignments are performed with MUSCLE if the pipeline flag `--use_muscle` is provided. Trimming is performed using [trimal][1] using the settings `-gapthreshold 0.12 -terminalonly -gw 1`. 

- **`03_alignments_hmmcleaned`**

  Contains a subfolder for each batch, with trimmed alignments that have been cleaned using [HmmCleaner][2] with default settings.


- **`04_tree_files`**

  Contains a subfolder for each batch, with tree files in newick format, derived from trimmed and quality-controlled alignments. By default, trees are generated using [IQTree][3] with the settings `-m GTR+G`. If the pipeline parameter `--bootstraps` was provided, bootstraps are calculated with the options `-m GTR+G -bb 1000 -bnni`. Alternatively, if the pipeline parameter `--use_fasttree` is provided, trees will be generated using [FastTreeMP][7]; if the pipeline parameter `--bootstraps` was provided, bootstraps are calculated using the SH test.

- **`05_trim_tips`**

  Contains tree files with long tips pruned out via the following processes:

  - Trim tips that > relative_cutoff and >10 times longer than sister branch 
  - Trim any tips that are > absolute_cutoff

  Default values for relative_cutoff and absolute_cutoff are 0.2 and 0.4, respectively. These values will be dataset specific and can be altered using the parameters `--process_04_trim_tips_relative_cutoff <float>` and `--process_04_trim_tips_absolute_cutoff <float>`.

- **`06_masked_tips`**

  Contains pruned tree files where close alleles from same sample have been removed. This process is intended to remove all but one of multiple terminals from the same sample, i.e. not deep paralogs but two alleles or paralogs that are very close together. The tip that has the most unambiguous, well-aligned characters in the trimmed alignment is kept.

- **`07_cut_internal_branches`**

  Contains tree files with deep paralogs removed, by cutting long internal branches above a given length (default is 0.3, user configurable with the `--process_06_branch_length_cutoff <float>` parameter. Only trees with a minimum number of taxa after pruning are retained (default value 3, user configurable with the parameter `--process_06_minimum_taxa <int>`. 

- **`08_selected_alignments_batch_folders`**

  Contains a subfolder for each batch, with fasta files of alignments of sequences present in the final, QC'd trees from the previous step.

- **`09_outgroups added`**

  Contains a subfolder for each batch, with fasta files of alignments from the previous step, with outgroup sequences added. If 'internal' outgroup taxa have been specified but some of these sequences have been removed by previous QC steps, these sequences are added back to the fasta file. 

- **`10_realigned`**

  Contains a subfolder for each batch, with fasta files of re-aligned, re-trimmed sequences from the previous step.

- **`11_realigned_trees`**

  Contains a subfolder for each batch, with tree files in newick format, derived from re-aligned, re-trimmed sequences from the previous step. By default, trees are generated using [IQTree][3] with the settings `-m GTR+G`. If the pipeline parameter `--bootstraps` was provided, bootstraps are calculated with the options `-m GTR+G -bb 1000 -bnni`. Alternatively, if the pipeline parameter `--use_fasttree` is provided, trees will be generated using [FastTreeMP][7]; if the pipeline parameter `--bootstraps` was provided, bootstraps are calculated using the SH test.

- **`12_prune_MO_trees`**, **`13_prune_RT_trees`**, **`14_prune_MI_trees`**

  Contains tree files for trees pruned using the MO, RT and MI methods, respectively. See the [Yang and Smith 2014 manuscript][4], Figure 1 for an explanation.

- **`15_selected_alignments_MO`**, **`16_selected_alignments_RT`**, **`17_selected_alignments_MI`**

  Contains a subfolder for each batch, with fasta files of alignments corresponding to sequences present in tree files output by the MO, MI and RT methods, respectively.

- **`18_alignments_stripped_names_MO`**

  Contains fasta files of alignments corresponding to sequences present in tree files output by the MO method, with sequences names stripped and suitable for concatenation.

- **`19_alignments_stripped_names_MO_realigned`**

  Contains fasta files of re-aligned sequences from MO alignments from the previous step.

- **`20_alignments_stripped_names_RT`**

  Contains  fasta files of alignments corresponding to sequences present in tree files output by the RT method, with sequences names stripped and suitable for concatenation.

- **`21_alignments_stripped_names_RT_realigned`**

  Contains fasta files of re-aligned sequences from RT alignments from the previous step.

- **`22_alignments_stripped_names_MI`**

  Contains fasta files of alignments corresponding to sequences present in tree files output by the MI method, with sequences names stripped and suitable for concatenation.

- **`23_alignments_stripped_names_MI_realigned`**

  Contains fasta files of re-aligned sequences from RT alignments from the previous step.

- **`outgroup_coverage_report.tsv`**

  A tab-separated-value file detailing outgroup coverage for each gene `fasta` file in your input directory. This file is produced by the first process in the pipeline; you can check this while the pipeline continues running to ensure you're happy with your outgroup selections, rather than waiting for the pipeline to complete. 

- **`<your_external_outgroups_file>_sanitised.fasta`**
  
  If you provided a fasta file with 'external' outgroup sequences, this file will contain the same sequences with 'sanitised' names as required by the pipeline; this involves replacing any dots in the sample name or gene name with underscores.

[1]: http://trimal.cgenomics.org/ "Link to trimal website"
[2]: https://bmcecolevol.biomedcentral.com/articles/10.1186/s12862-019-1350-2 "Link to HmmCleaner manuscript"
[4]: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4209138/ "Link to the Yang and Smith 2014 manuscript"
[3]: http://www.iqtree.org/ "Link to IQtree website"
[5]: https://mafft.cbrc.jp/alignment/software/ "Link to mafft website"
[6]: https://www.ebi.ac.uk/seqdb/confluence/display/JDSAT/Clustal+Omega+Help+and+Documentation "Link to Clustal Omega website"
[7]: http://www.microbesonline.org/fasttree/#OpenMP "Link to FastTree documentation"