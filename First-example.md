Create file **nfcore_demo.config** with contents,
```nextflow
params {
    run_multiqc = false             // Control when multiqc process is run.
    image_mounts = null             // Bind-mount specs for squashfs images:
    slurm_account = ''              // Value to pass with sbatch '--account' option
}

process {
    executor = 'slurm'
    scratch = false
    clusterOptions  = "--account=${params.slurm_account} --nodes=1"
    containerOptions = { params.image_mounts ? "-B ${params.image_mounts}" : '' }

    maxRetries = 3
    errorStrategy           = { task.attempt < process.maxRetries ? 'retry' : 'ignore' }

    withName: MULTIQC {
        ext.when = { params.run_multiqc }
    }
}

profiles {
    apptainer {
        apptainer.enabled = true
        apptainer.envWhitelist = "APPTAINER_MESSAGELEVEL"
    }
}

// Don't clean-up or workDir image won't be complete.
cleanup = false
```
Create file **params_run_1.yaml** of the following format.

```yaml
# Specify file with list of parameter files that defines the pipeline segmentation.
meta: 'input/run_1/meta.csv'
dump_hashes: true

nfcore_demo_pipeline: 'nf-core/taxprofiler'
nfcore_demo_opts: '-profile test,apptainer'
nfcore_demo_params_file: null # '/path/to/nfcore/demo/params.yml' # Generate with `nf-core launch`
nfcore_demo_samplesheet: '/path/to/samplesheet/input.csv' # The samplesheet
nfcore_demo_databases: '/path/to/samplesheet/input.csv' # The databases file
nfcore_demo_add_config: 'nfcore_demo.config' # Set configuration, e.g. resources, for nf-core/demo

# SLURM user info lines
# For example:
# slurm:
#   passwd_line: 'slurm:x:400:400:Slurm:/var/lib/slurm:/sbin/nologin'
#   group_line:  'slurm:x:400:'
slurm:
  passwd_line: ''           # Use output of 'grep slurm /etc/passwd'
  group_line: ''            # Use output of 'grep slurm /etc/group'
#
# Bind mounts required to enable SLURM inside singularity container.
#
# For example:
# bind_mounts: '/run,/alt/system/opt,/usr/bin/munge,/lib64/libmunge.so.2,/lib64/liblua-5.4.so,/lib64/libjson-c.so.5,/lib64/libz.so.1,/lib64/liblz4.so.1'
bind_mounts: ''

#
# Environment variables to pass to singularity container that runs nextflow and slurm.
#
# for example:
# env_vars: 'LD_LIBRARY_PATH=${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}/lib64:/lib/x86_64-linux-gnu:/lib/x86_64-linux-gnu/terminfo,PATH=\${JAVA_HOME:+\$JAVA_HOME:}/alt/system/opt/slurm/bin:$PATH'
env_vars: ''
```
Create file **input/run_1/params_init.yaml** which disables all pipeline functionality.
```
config_profile_name                    : 'segmented execution test'
config_profile_description             : 'disable all pipeline functionality'

## Input data
perform_shortread_qc                   : false
perform_shortread_redundancyestimation : false
perform_longread_qc                    : false
shortread_qc_mergepairs                : false
perform_shortread_complexityfilter     : false
perform_shortread_hostremoval          : false
perform_longread_hostremoval           : false
perform_runmerging                     : false
hostremoval_reference                  : '/path/to/nf-core/test_datasets/taxprofiler/genome.fa
sta'
run_kaiju                              : false
run_kraken2                            : false
run_bracken                            : false
run_malt                               : false
run_metaphlan                          : false
run_centrifuge                         : false
run_diamond                            : false
run_krakenuniq                         : false
run_motus                              : false
run_ganon                              : false
run_krona                              : false
run_kmcp                               : false
krona_taxonomy_directory               : '/path/to/nf-core/test_datasets/taxprofiler/krona_tax
onomy.tab'
malt_save_reads                        : false
kraken2_save_reads                     : false
centrifuge_save_reads                  : false
run_profile_standardisation            : false
```
Create file **input/run_1/meta.csv** with contents,
```yaml
params_file
input/run_1/params_1.yaml
input/run_1/params_2.yaml
input/run_1/params_3.yaml
input/run_1/params_4.yaml
```

Create 4 parameter files.
```bash
for I in {1..4}; do cp params_init.yaml params_${I}.yaml; done
```
Append the following lines to the corresponding parameter file.

**input/run_1/params_1.yaml**
```yaml
config_profile_name                    : 'run_0 segment 1'
config_profile_description             : 'Test of segmented execution'

perform_shortread_qc                   : true
perform_longread_qc                    : true
```
**input/run_1/params_2.yaml**
```yaml
config_profile_name                    : 'run_0 segment 2'
config_profile_description             : 'Test of segmented execution'

perform_shortread_qc                   : true
perform_longread_qc                    : true
perform_longread_hostremoval           : true
```
**input/run_1/params_3.yaml**
```yaml
config_profile_name                    : 'run_0 segment 3'
config_profile_description             : 'Test of segmented execution'

perform_shortread_qc                   : true
perform_longread_qc                    : true
perform_longread_hostremoval           : true
run_kaiju                              : true
run_kraken2                            : true
run_bracken                            : true
```
**input/run_1/params_4.yaml**
```yaml
config_profile_name                    : 'run_0 segment 4'
config_profile_description             : 'Test of segmented execution'

perform_shortread_qc                   : true
perform_longread_qc                    : true
perform_longread_hostremoval           : true
run_kaiju                              : true
run_kraken2                            : true
run_bracken                            : true
run_multiqc                            : true
```
Run the pipeline
```bash
$> nextflow run local/nf-segmented -profile apptainer -params-file params_run_1.yaml --outdir results_run_1
```
### Exploring run results
Directory **results_run_1** will have structure,
```bash
├── nextflow.log
├── nextflow.out
├── nfcore_demo
│   ├── bracken
│   ├── fastp
│   ├── fastqc
│   ├── kaiju
│   ├── kraken2
│   ├── multiqc
│   ├── nanoq
│   ├── nextflow_1.log                          # Log from NFCORE_DEMO task 1
│   ├── nextflow_2.log                          # Log from NFCORE_DEMO task 2
│   ├── nextflow_3.log                          # Log from NFCORE_DEMO task 3
│   ├── nextflow_4.log                          # Log from NFCORE_DEMO task 4
│   ├── pipeline_info
│   ├── pipeline_info
│   │   ├── execution_trace_2025-07-31_22-02-20.txt    # task 1
│   │   ├── execution_trace_2025-07-31_22-06-01.txt    # task 2
│   │   ├── execution_trace_2025-07-31_22-08-30.txt    # task 3
│   │   └── execution_trace_2025-07-31_22-10-40.txt    # task 4
│   ├── porechop_abi
│   └── samtools
├── pipeline_info                                           # pipeline_info from nf-segmented
│   ├── execution_report_2025-07-31_15-02-10.html
│   ├── execution_timeline_2025-07-31_15-02-10.html
│   ├── execution_trace_2025-07-31_15-02-10.txt
│   └── pipeline_dag_2025-07-31_15-02-10.html
└── squash_work
    ├── work_1.sqfs                          # Workdir image from NFCORE_DEMO task 1
    ├── work_2.sqfs                          # Workdir image from NFCORE_DEMO task 2
    ├── work_3.sqfs                          # Workdir image from NFCORE_DEMO task 3
    └── work_4.sqfs                          # Workdir image from NFCORE_DEMO task 4
```
The workdirs of the nested workflow have been deleted, but the images remain in the workdir of pipeline nf-segmented and are published in the outdir.  You can navigate to the workdir of the 4th NFCORE_DEMO task, grab the launch command from .command.run script, change 'exec' to 'shell', drop the trailing BASH command and launch the container.  See that the images are mounted with,
```bash
Singularity> mount | grep work_
/dev/loop2 on /.../nextflow/run/squash_work/work/0d/96159793742510c73dca62c20778dd/work_1 type
 squashfs (ro,nosuid,nodev,relatime,errors=continue)
/dev/loop3 on /.../nextflow/run/squash_work/work/40/dd153fa1c6733f137026dcb03476bc/work_2 type
 squashfs (ro,nosuid,nodev,relatime,errors=continue)
/dev/loop4 on /.../nextflow/run/squash_work/work/10/46faddec63feab88871dba69f45e1f/work_3 type
 squashfs (ro,nosuid,nodev,relatime,errors=continue)
```
For convenience while exploring, environment variables `wk1,wk2,...` are defined in the container with the corresponding mount paths.
```bash
$ wk1=\path\to\work_1
$ wk2=\path\to\work_2
...
```
Additionally, when `--create_workdir_symlinks` is set on the command line or through a params-file, symbolic links `work_1,work_2,...` are defined in the task workdir with these values.
```bash
$ ln -s \path\to\work_1 work_1
$ ln -s \path\to\work_2 work_2
...
```
These links are created to facilitate
    exploration of the container's file system during and after a
    pipeline run.

Try listing the contents of the first of these mount points, both inside the container and outside the container.  The contents should only be visible outside the container when `--keep_workdir` was provided on the command-line, or `params.keep_workdir: true` was passed in a params-file.
Did you notice that the 4th image is not mounted here?  The 4th task has mounted the workdir images from tasks 1-3.  I have constructed the segmentation so that the only process that is run in the 4th task is multiqc.  If you want to mount the image, look in the workdir of the last SQUASH_WORK task.  This will have both the image and a link to its path of origin.  A mount directive can be constructed from these and added to the container launch command.