Create a YAML file **params_run_1.yaml** of the following format.

```yaml
# Specify file with list of parameter files that defines the pipeline segmentation.
meta: 'input/run_1/meta.csv'
dump_hashes: true

nfcore_demo_pipeline: 'nf-core/taxprofiler'
nfcore_demo_opts: '-profile test,apptainer'
nfcore_demo_params_file: 'nf_core_demo_params.yaml' # '/path/to/nfcore/demo/params.yml' # Generate with `nf-core launch`
nfcore_demo_samplesheet: '/path/to/samplesheet/input.csv' # The samplesheet
nfcore_demo_databases: '/path/to/samplesheet/input.csv' # The databases file
nfcore_demo_add_config: '/path/to/nf-core/demo/custom.config' # Set configuration, e.g. resources, for nf-core/demo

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
Create file **input/run_1/meta.csv** with contents,
```yaml
params_file
input/run_1/params_1.yaml
input/run_1/params_2.yaml
input/run_1/params_3.yaml
input/run_1/params_4.yaml
```

Create 4 parameter files,
**input/run_1/params_1.yaml**
```yaml
config_profile_name                    : 'Test profile'
config_profile_description             : 'Minimal test dataset to check pipeline function'

## Input data
perform_shortread_qc                   : true
perform_shortread_redundancyestimation : false
perform_longread_qc                    : true
shortread_qc_mergepairs                : false
perform_shortread_complexityfilter     : false
perform_shortread_hostremoval          : false
perform_longread_hostremoval           : false
perform_runmerging                     : false
hostremoval_reference                  : '/path/to/nf-core/test_datasets/taxprofiler/genome.fasta'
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
krona_taxonomy_directory               : '/path/to/nf-core/test_datasets/taxprofiler/krona_taxonomy.tab'
malt_save_reads                        : true
kraken2_save_reads                     : true
centrifuge_save_reads                  : true
run_profile_standardisation            : false
```
**params_2.yaml**
```yaml
config_profile_name                    : 'Test profile'
config_profile_description             : 'Minimal test dataset to check pipeline function'

## Input data
perform_shortread_qc                   : true
perform_shortread_redundancyestimation : false
perform_longread_qc                    : true
shortread_qc_mergepairs                : false
perform_shortread_complexityfilter     : false
perform_shortread_hostremoval          : false
perform_longread_hostremoval           : true
perform_runmerging                     : false
hostremoval_reference                  : '/path/to/nf-core/test_datasets/taxprofiler/genome.fasta'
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
krona_taxonomy_directory               : '/path/to/nf-core/test_datasets/taxprofiler/krona_taxonomy.tab'
malt_save_reads                        : true
kraken2_save_reads                     : true
centrifuge_save_reads                  : true
run_profile_standardisation            : false
```
**params_3.yaml**
```yaml
config_profile_name                    : 'Test profile'
config_profile_description             : 'Minimal test dataset to check pipeline function'

## Input data
perform_shortread_qc                   : true
perform_shortread_redundancyestimation : false
perform_longread_qc                    : true
shortread_qc_mergepairs                : false
perform_shortread_complexityfilter     : false
perform_shortread_hostremoval          : false
perform_longread_hostremoval           : true
perform_runmerging                     : false
hostremoval_reference                  : '/path/to/nf-core/test_datasets/taxprofiler/genome.fasta'
run_kaiju                              : true
run_kraken2                            : true
run_bracken                            : true
run_malt                               : false
run_metaphlan                          : false
run_centrifuge                         : false
run_diamond                            : false
run_krakenuniq                         : false
run_motus                              : false
run_ganon                              : false
run_krona                              : false
run_kmcp                               : false
krona_taxonomy_directory               : '/path/to/nf-core/test_datasets/taxprofiler/krona_taxonomy.tab'
malt_save_reads                        : true
kraken2_save_reads                     : true
centrifuge_save_reads                  : true
run_profile_standardisation            : false
```
**params_4.yaml**
```yaml
config_profile_name                    : 'Test profile'
config_profile_description             : 'Minimal test dataset to check pipeline function'

## Input data
perform_shortread_qc                   : true
perform_shortread_redundancyestimation : false
perform_longread_qc                    : true
shortread_qc_mergepairs                : false
perform_shortread_complexityfilter     : false
perform_shortread_hostremoval          : false
perform_longread_hostremoval           : true
perform_runmerging                     : false
hostremoval_reference                  : '/path/to/nf-core/test_datasets/taxprofiler/genome.fasta'
run_kaiju                              : true
run_kraken2                            : true
run_bracken                            : true
run_malt                               : false
run_metaphlan                          : false
run_centrifuge                         : false
run_diamond                            : false
run_krakenuniq                         : false
run_motus                              : false
run_ganon                              : false
run_krona                              : false
run_kmcp                               : false
krona_taxonomy_directory               : '/path/to/nf-core/test_datasets/taxprofiler/krona_taxonomy.tab'
malt_save_reads                        : true
kraken2_save_reads                     : true
centrifuge_save_reads                  : true
run_profile_standardisation            : false

run_multiqc                            : true
```

Create **nfcore_demo.config**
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
Run the pipeline
```bash
$> nextflow run local/nf-segmented -profile apptainer -params-file params_run_1.yaml
```