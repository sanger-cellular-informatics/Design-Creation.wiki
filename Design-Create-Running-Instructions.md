Instructions on how to use this software to create designs.

There is a GUI interface to create Gibson designs in [LIMS2](http://www.sanger.ac.uk/htgt/lims2/user/gibson_design_gene_pick) and [WGE](http://www.sanger.ac.uk/htgt/wge/gibson_designer).
You should use these if possible, otherwise the rest of this wiki explains how to run this software from the command line and how to run in multiple designs at a time.

# API
* The API client for both systems is [LIMS2::REST::Client](https://github.com/htgt/LIMS2-REST-Client).
* The setup for the API is done through a YAML config file, the path to which is always stored in the `LIMS2_REST_CLIENT_CONFIG` env variable.
    * Example file: `/nfs/team87/farm3_lims2_vms/conf/lims2-live-rest-client.conf`
* Make sure to point to the correct config file before running any designs with the --persist flag.

# Setup
* ssh into one of our t87 vms.
    ssh t87-dev
* Setup your environment to point to a appropriate database.
    use lims2-devel
* If persisting the design to a database you must setup the appropriate `LIMS2_REST_CLIENT_CONFIG` env variable.
    export LIMS2_REST_CLIENT_CONFIG=~/workspace/LIMS2-HTGT-Migrate/tmp/lims2-sp12-rest-client.conf

# Single Design
* Use the following command to list all the types of designs you can make: `design-create`
* To look at the options for a specific design type:

```
    design-create [cmd-name]
    design-create gibson-design-exon
```

* There will be many options for each command, a description of what each option means will be shown.
* Most of the parameters are optional ( they default to a sensible value ), but some are compulsory.
* To run the design use the command like this:

```
    design-create [cmd-name] [options]
    design-create gibson-design-exon --dir test_dir --target-gene HGNC:253 --five-prime-exon ENSE00001245 --debug --persist
```

* Important Parameters:
    * --persist : saves the design in LIMS2 / WGE
    * --dir : Path to the working directory
    * --debug : Show more logging output
    * --target-gene : Name of target gene
    * --five-prime-exon : Ensemble exon id for single target exon or the 5' most exon if targeting multiple exons
    * --three-prime-exon : Ensemble exon id for 3' most exon, must also specify a five-prime-exon
    * --created-by : LIMS2 username ( email address ) that will be associated with the design

## Multiple Designs
* Use the [create-multiple-designs.pl](https://github.com/htgt/Design-Creation/blob/devel/bin/create-multiple-designs.pl) script.
    * Script has pod documentation on its usage: `create-multiple-designs.pl --man`
* Uses a template spreadsheet with columns corresponding to the command line options given to the `design-create` command ( without the `--` )
* You can check the input of the file first by running in dry-run mode:
    create-multiple-designs.pl --file [design csv file] --dir [your work directory] --dry-run
* If you are happy with the output run the command in persist mode:
    create-multiple-designs.pl --file [design csv file] --dir [your work directory] --persist
* If run with the persist flag then design attempt records will be created in LIMS2, you can use this to track
the progress of the designs.
* Notes on design template file:
    * The design file must be in the csv format.
    * The column headers must match up with the command line parameters ( apart from the comment column )
    * Leave a cell blank if you want to use the default values.

### Running on the Farm
* When you are designing on hundreds of designs it is best to run the design creation jobs on the farm.
* You still use the `create-multiple-designs.pl` script but submit the job to the farm in a job array.
* First log into the farm and setup your environment to point to the appropriate database.

```
ssh farm3-login
source /nfs/team87/farm3_lims2_vms/conf/run_in_farm3 lims2_live
```

* The `run_in_farm3` config file can take multiple options for setting up which database to persist to:
    * lims2_live
    * lims2_staging
    * wge
    * wge_devel
    * Path to custom rest client config file
* Setup folders needed to run job, the main folder should be `/lustre/scratch109/sanger/[your username]/design-create`, then create these subfolders
    * `designs_workdir`
    * `input`
    * `error`
    * `output`
* You will then need to split up your design targets spreadsheet into multiple roughly equal sized files, I do this with the following commands.
    * the `-l` option in the split command specifies how many lines you want in each output file, change as appropriate.

```
tail -n +2 designs.csv | split -d -l 50 - split_
for file in split_*; do head -n 1 designs.csv > tmp_file; cat $file >> tmp_file; mv -f tmp_file $file; done
```

* Place all the input files in the `input` folder.
* Now you can submit the job to the farm, using a command like this one
* :exclamation: WARNING, this will run in persist mode

```
bsub -J"eucomm-tools-shorten-arm[1-3]" -G team87-grp -R"select[mem>2500] rusage[mem=2500] span[hosts=1]" -M2500 -n2 -o output/eucomm-tools-shorten-arm.%J-%I -e error/eucomm-tools-shorten-arm.%J-%I ~/workspace/Design-Creation/bin/farm-wrapper-script.sh
```

* You can keep track of the progress of the designs by viewing the design attempts page on LIMS2 / WGE.
* There will be designs that failed, to help retry these designs there is a helper script you can use [parse_failed_design_attempts.pl](https://github.com/htgt/Design-Creation/blob/devel/script/parse_failed_design_attempts.pl)
    * Detailed Usage instructions are in the script.

## Single Step
* If debugging and developing you may want to run single steps in the design creation process.
* To see a list of steps available use: `design-create-step`
* Each command will have instructions on what command line options it uses.
