## Managing computing resources

The config file `yang-and-smith-rbgv.config` can be edited to suit the computing resources available on your local machine, and it can also be used to specify resource requests when running the pipeline and submitting jobs via a scheduling system such as SLURM. **Note** that this is a feature of Nextflow and applies to all Nextflow scripts as described [here][1]. This can be achieved by defining `profiles` in the config file; the `yang-and-smith-rbgv.config` file provided has the profiles `standard` and `slurm`. 

By [default][2], if you run the `yang-and-smith-rbgv-pipeline.nf` script without specifying a profile (e.g. by using the parameter `-profile slurm`), Nextflow will use the profile `standard`. If you open the `yang-and-smith-rbgv.config` in a text editor and find the definition of the `standard` profile (line beginned with `standard {`), you'll see it's possible to specify resources for each Nextflow `process` that is defined in the `yang-and-smith-rbgv-pipeline.nf` script. For example:

     standard {
             process {
                 withName: align_paralogs_01 {
                     cpus = { 2 * task.attempt }
                     memory = { 2.GB * task.attempt }
                     errorStrategy  = { task.exitStatus in 137..143 ? 'retry' : 'terminate' }
                     maxRetries = 3
                 }

                 ...(some processes not shown)...

                 withName: mask_tips_05 {
                     cpus = { 2 * task.attempt }
                     memory = { 1.GB * task.attempt }
                     errorStrategy  = { task.exitStatus in 137..143 ? 'retry' : 'terminate' }
                     maxRetries = 3
                 ...etc

Here, you can see that there are specific resources allocated to the processes `align_paralogs_01` and `mask_tips_05`. As you might expect (and can directly view by opening the `yang-and-smith-rbgv-pipeline.nf` script in a text editor), these processes execute scripts performing alignments and phylogenetic tree manipulation, respectively. If you are editing the `standard` profile to better suit the resources on your local machine, the main values to change will be the number of **cpus**  and the **memory** (RAM). 

If you look at the `slurm` profile:

     slurm {
        process {
            withName: align_paralogs_01 {
                cpus = { 30 * task.attempt }
                memory = { 30.GB * task.attempt }
                errorStrategy  = { task.exitStatus in 137..143 ? 'retry' : 'terminate' }
                maxRetries = 3
                time = '24h'
            }
     ...etc

...you'll see there's an extra important parameter: **time**. Most HPC scheduling systems require the user to specify a desired wall-time; you might need a bit of trial and error to work out the appropriate time requests for you given dataset and the wall-time limits of your HPC. Other options can also be specified as described in the Nextflow documentation [here][3]. 
 

**#CJJ: to add `--num_forks <int>` to Nextflow script**

By [default][4], Nextflow will try to run as many processes in parallel as possible, equal to the number of CPU cores available minus 1. For example, if you provide read forward and reverse read files for 10 samples, the process `reads_first_with_unpaired` will be launched as ten parallel tasks (one for each sample) if computing resources allow. If you want to limit this behaviour (e.g. to keep some computing resources free for other tasks), use the `yang-and-smith-rbgv-pipeline.nf` parameter `--num_forks <int>`. For example, if you provide the parameter `--num_forks 2`, only two process 'instances' will be run for `align_paralogs_01` in parallel (each instance using 2 cpus and 2GB RAM if you're using the unaltered `standard` profile).



[1]:https://www.nextflow.io/docs/latest/config.html#process-selectors "Link to Nextflow config process resource documentation"
[2]:https://www.nextflow.io/docs/latest/config.html?highlight=profile#config-profiles "Link to Nextflow profile documentation"
[3]:https://www.nextflow.io/docs/latest/executor.html#executors "Link to Nextflow executor documentation"
[4]:https://www.nextflow.io/docs/latest/process.html?highlight=maxforks#maxforks "Link to Nextflow maxforks documentation"