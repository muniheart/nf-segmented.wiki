The configuration of pipeline segmentation can now be specified in YAML format.

Copy file `params_run_1.yaml` to `params_run_2.yaml`.
Make the following change,
```
meta: 'input/run_2/meta.yaml'
```
Create file `input/run_2/meta.yaml` with contents,
```
- main:
    batch_size                             : 1
  nested: &nested_1
    alias: "nested_1"
    config_profile_name                    : 'segmented execution test'
    config_profile_description             : 'short/long read qc'
    ## Input data
    perform_shortread_qc                   : false
    perform_shortread_redundancyestimation : false
    perform_longread_qc                    : false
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
    krona_taxonomy_directory               : '/path/to/nf-core/test_datasets/taxprofiler/krona
_taxonomy.tab'
    malt_save_reads                        : false
    kraken2_save_reads                     : false
    centrifuge_save_reads                  : false
    run_profile_standardisation            : false
    perform_shortread_qc                   : true
    perform_shortread_redundancyestimation : true
    perform_longread_qc                    : true
    shortread_qc_mergepairs                : true
- main:
    batch_size                             : 1
  nested: &nested_2
    alias: "nested_2"
    <<: *nested_1
    perform_runmerging                     : true
    perform_shortread_complexityfilter     : true
    perform_shortread_hostremoval          : true
    perform_longread_hostremoval           : true
- main:
    batch_size                             : 1
  nested: &nested_3
    alias: "nested_3"
    <<: *nested_2
    run_kaiju                              : true
- main:
    batch_size                             : 1
  nested: &nested_4
    alias: "nested_4"
    <<: *nested_2
    run_kraken2                            : true
    run_bracken                            : true
- main:
    batch_size                             : -1
  nested: &nested_5
    alias: "nested_5"
    <<: *nested_3
    <<: *nested_4
    run_multiqc                            : true
```
This defines 5 segments.  Each section `main` specifies key:value pairs to be added to the params scope of the main pipeline for the corresponding segment, while each section `nested` specifies key:value pairs to be added to the params scope of the nested pipeline.  Parameter `params.batch_size` has been added to easily allow segmentation by batching input datasets.  The samplesheet will be partitioned into batches that are close in size to the value of `params.batch_size` without splitting a `sample` across batches.  This insures that run-merging will not be broken.  A value of `params.batch_size:-1`, as in the last segment above, specifies that the samplesheet should not be split.  This insures that MULTIQC runs all samples at once.

Given the samplesheet,
```
sample,run_accession,instrument_platform,fastq_1,fastq_2,fasta
2611,ERR5766174,ILLUMINA,,,/nf-core/test_datasets/taxprofiler/ERX5474930_ERR5766174_1.fa.gz
2612,ERR5766176,ILLUMINA,/nf-core/test_datasets/taxprofiler/ERX5474932_ERR5766176_1.fastq.gz,/nf-core/test_datasets/taxprofiler/ERX5474932_ERR5766176_2.fastq.gz,
2612,ERR5766176_B,ILLUMINA,/nf-core/test_datasets/taxprofiler/ERX5474932_ERR5766176_B_1.fastq.gz,/nf-core/test_datasets/taxprofiler/ERX5474932_ERR5766176_B_2.fastq.gz,
2612,ERR5766180,ILLUMINA,/nf-core/test_datasets/taxprofiler/ERX5474936_ERR5766180_1.fastq.gz,,
2613,ERR5766181,ILLUMINA,/nf-core/test_datasets/taxprofiler/ERX5474937_ERR5766181_1.fastq.gz,/nf-core/test_datasets/taxprofiler/ERX5474937_ERR5766181_2.fastq.gz,
ERR3201952,ERR3201952,OXFORD_NANOPORE,/nf-core/test_datasets/taxprofiler/ERR3201952.fastq.gz,,
2614,ERR3201952,OXFORD_NANOPORE,,,/nf-core/test_datasets/taxprofiler/ERR3201952_dup.fa.gz
```
and a value `batch_size: 1`, the samplesheet will be split into 5 samplesheets, one per `sample` value,
```
sample        samplesheet
2611          samplesheet_1.csv
2612          samplesheet_2.csv
2613          samplesheet_3.csv
ERR3201952    samplesheet_4.csv
2614          samplesheet_5.csv
```
A parameters file will be produced for each nested-params section,
```
params_1.yaml
params_2.yaml
params_3.yaml
params_4.yaml
params_5.yaml
```

For each segment, pairs of ( samplesheet, params-file ) are generated.  Together these comprise 21 pairs.  Note that the last segment uses the full samplesheet, so only one pair ( samplesheet.csv, params_5.yaml ) is generated.

The nested workflow is run once per ( samplesheet, params-file ) pair.  The order of the tasks is important.  Due to the structure of the nested params, pipeline features are successively enabled, thus for each samplesheet, the params-files must be used in numeric order.  The order of samplesheets for a given params-file is not important.