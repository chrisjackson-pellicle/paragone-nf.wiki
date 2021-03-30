## Managing computing resources

The config file `hybpiper-rbgv.config` can be edited to suit the computing resources available on your local machine, and it can also be used to specify resource requests when running the pipeline and submitting jobs via a scheduling system such as SLURM. **Note** that this is a feature of Nextflow and applies to all Nextflow scripts as described [here][4]. This can be achieved by defining `profiles` in the config file; the `hybpiper-rbgv.config` file provided has the profiles `standard` and `slurm`. 

By [default][6], if you run the `hybpiper-rbgv-pipeline.nf` script without specifying a profile (e.g. by using the parameter `-profile slurm`), Nextflow will use the profile `standard`. If you open the `hybpiper-rbgv.config` in a text editor and find the definition of the `standard` profile (line beginned with `standard {`), you'll see it's possible to specify resources for each Nextflow `process` that is defined in the `hybpiper-rbgv-pipeline.nf` script. For example:

     standard {
             process {
                 withName: reads_first_with_unpaired{
                     cpus = { 2 * task.attempt }
                     memory = { 2.GB * task.attempt }
                     errorStrategy  = { task.exitStatus in 137..141 ? 'retry' : 'terminate' }
                     maxRetries = 3
                 }

                 ...(some processes not shown)...

                 withName: summary_stats {
                     cpus = { 1 * task.attempt }
                     memory = { 1.GB * task.attempt }
                     errorStrategy  = { task.exitStatus in 137..143 ? 'retry' : 'terminate' }
                     maxRetries = 3
                 ...etc

Here, you can see that there are specific resources allocated to the processes `reads_first_with_unpaired` and `summary_stats`. As you might expect (and can directly view by opening the `hybpiper-rbgv-pipeline.nf` script in a text editor), these processes execute the HybPiper scripts `reads_first.py` and `hybpiper_stats.py`, respectively. If you are editing the `standard` profile to better suit the resources on your local machine, the main values to change will be the number of **cpus**  and the **memory** (RAM). 

If you look at the `slurm` profile:

     slurm {
        process {
            withName: reads_first_with_unpaired{
                cpus = { 30 * task.attempt }
                memory = { 30.GB * task.attempt }
                errorStrategy  = { task.exitStatus in 137..141 ? 'retry' : 'terminate' }
                maxRetries = 3
                time = '24h'
            }
     ...etc

...you'll see there's an extra important parameter: **time**. Most HPC scheduling systems require the user to specify a desired wall-time; you might need a bit of trial and error to work out the appropriate time requests for you given dataset and the wall-time limits of your HPC. Other options can also be specified as described in the Nextflow documentation [here][5]. 
 
By [default][7], Nextflow will try to run as many processes in parallel as possible, equal to the number of CPU cores available minus 1. For example, if you provide read forward and reverse read files for 10 samples, the process `reads_first_with_unpaired` will be launched as ten parallel tasks (one for each sample) if computing resources allow. If you want to limit this behaviour (e.g. to keep some computing resources free for other tasks), use the `hybpiper-rbgv-pipeline.nf` parameter `--num_forks <int>`. For example, if you provide the parameter `--num_forks 2`, only two process 'instances' will be run for `reads_first_with_unpaired` in parallel (each instance using 2 cpus and 2GB RAM if you're using the unaltered `standard` profile).