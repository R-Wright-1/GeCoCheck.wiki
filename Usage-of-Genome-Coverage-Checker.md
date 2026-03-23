## Note these directions are for v0.0.5

## Prerequisites

Before running GeCoCheck, we're expecting that you've run a taxonomic classifier on your samples and have four key things:
- Unzipped fastq files with ```.fastq``` file extension (a single merged file containing forward and reverse reads for each sample - **these should be the exact files used for running your taxonomic classifier as the sequence ID's need to match between these and the raw outputs**)
- Raw output files
- Kraken kreport files *or* a summary of the taxa identified in your samples at the species level
- Metadata file containing sample names in one column (it is expected that these will be the same for each of the file names with their respective extensions) and the grouping in the second column. This should be a CSV file, but the extension doesn't matter

Currently, I have developed this to work with either Kraken 2 or Kaiju. It should also work with either Kraken 1 or KrakenUniq as they have the same output as Kraken 2, but I have not tested this. I have provided examples of how to run GeCoCheck with either Kraken or Kaiju output. The only difference here in the way that GeCoCheck runs is that with Kraken, "children" are included in the output (so reads that are classified at the strain level are included when running). Kaiju doesn't give the kreport output to determine this easily, so I haven't included this at present. If there is an easy way to convert the Kaiju output to a Kraken kreport format then this could be added in the future. 

> **If you have used a different taxonomic classifier that gives a similar output format and you'd like to run Genome Coverage Checker on that, please get in touch! I'd love to adapt this to work with other classifiers but don't have output of my own to work on, so I'd be happy to help with this.** The key thing is that the classifier *must* give a read-by-read output to work with GeCoCheck, so it will not work with something like MetaPhlAn or mOTUs that both identify only marker genes and not all reads. 

## Kraken files necessary

- Unzipped fastq files, as above
- Kraken2 kreport files with `.kreport` file extension
- Kraken2 raw outputs with `.kraken` file extension
- Metadata file, as above

## Kaiju files necessary

- Unzipped fastq files, as above
- Output from `kaiju2table` (i.e. tab-separated file containing five columns, `file`, `percent`, `reads`, `taxon_id`, `taxon_name`
- Kaiju raw outputs, still in the folder that Kaiju put them in and matching the names in the kaiju2table output (e.g. see the kaiju2table output below, and these files exist inside the kaiju_out folder)
- Metadata file, as above

kaiju2table output:
```
file    percent reads   taxon_id        taxon_name
kaiju_out/Blood10.fastq.out     2.626129        129485  36330   Plasmodium ovale
kaiju_out/Blood10.fastq.out     1.554808        76662   1351    Enterococcus faecalis
kaiju_out/Blood10.fastq.out     1.505666        74239   1280    Staphylococcus aureus
kaiju_out/Blood10.fastq.out     1.372093        67653   562     Escherichia coli
kaiju_out/Blood10.fastq.out     1.056962        52115   1747    Cutibacterium acnes
kaiju_out/Blood10.fastq.out     0.990966        48861   1290    Staphylococcus hominis
kaiju_out/Blood10.fastq.out     0.727633        35877   573     Klebsiella pneumoniae
kaiju_out/Blood10.fastq.out     0.702099        34618   1254    Pediococcus acidilactici
kaiju_out/Blood10.fastq.out     0.672306        33149   99481   Tetrasphaera japonica
kaiju_out/Blood10.fastq.out     0.545081        26876   40214   Acinetobacter johnsonii
kaiju_out/Blood10.fastq.out     0.525226        25897   1045774 Nocardioides lianchengensis
kaiju_out/Blood10.fastq.out     0.508149        25055   1773    Mycobacterium tuberculosis
kaiju_out/Blood10.fastq.out     0.480323        23683   470     Acinetobacter baumannii
kaiju_out/Blood10.fastq.out     0.397048        19577   2931390 Nocardioides sp. W7
kaiju_out/Blood10.fastq.out     0.382587        18864   994334  Jimgerdemannia flammicorona
```

## Other notes

By default, Genome Coverage Checker uses Bowtie 2 for mapping of reads to genomes. It can also use Minimap 2 (or both Bowtie 2 and Minimap 2), but we have found that Minimap 2 sometimes uses more threads/processors than it is given which can cause issues. We therefore removed this from the default options, so please use the Minimap 2 option with caution!

As Genome Coverage Checker runs, it will print out information to a log file `Genome Coverage Checker log time/datestamp.txt`. This will provide up to date information on where it is at in the pipeline. 

## Running Genome Coverage Checker

You can find examples of all of these in the example_data folder. These came from the Human Microbiome Project and we subsampled them for a previous workshop to have 25,000 paired reads in each sample. You can find more information on these samples [here](https://ibdmdb.org/downloads/html/products_MGX_2017-08-12.html) and [here](https://ibdmdb.org/results), but we used a small Kraken2 database for taxonomic classification.  

Basic usage with multiple samples with Kraken:
```
coverage_pipeline.py \
            --processors 6 \
            --sample_metadata sample_data_coverage_checker/mgs_metadata.csv \
            --project_name hmp_ibd \
            --fastq_dir example_data/fastq_dir \
            --kraken_kreport_dir example_data/kraken2_kreport_dir \
            --kraken_outraw_dir example_data/kraken2_outraw_dir \
            --output_dir hmp_coverage_checker \
            --genome_dir genomes \
            --bowtie2_db_dir bowtie2_db \
            --assembly_folder assembly_folder \
            --coverage_program Bowtie2
```
Note that on a M1 MacBook Air with 16GB RAM, a similar command (that included both Bowtie2 and Minimap2 and didn't skip the duplicate check) took ~15 minutes to run (with no read limit set). The main output from this is in the example_data folder.

Basic usage with multiple samples with Kaiju:
```
coverage_pipeline.py \
            --processors 6 \
            --fastq_dir fastq_dir \
            --kaiju_table example_table.kaiju \
            --kaiju_outraw_dir kaiju_outraw_dir \
            --output_dir example_output_kaiju \
            --sample_metadata mgs_metadata.csv \
            --project_name hmp_ibd \
            --genome_dir genomes \
            --bowtie2_db_dir bowtie2_db \
            --coverage_program Bowtie2
```

Some of the files created take up quite a lot of space. If you're happy with the output, go ahead and zip up/remove the intermediates that we won't need for plotting:
```
tar -czvf hmp_coverage_checker/reads_mapped.tar.gz hmp_coverage_checker/reads_mapped
tar -czvf hmp_coverage_checker/bowtie2_mapped.tar.gz hmp_coverage_checker/bowtie2_mapped
tar -czvf hmp_coverage_checker/minimap2_mapped.tar.gz hmp_coverage_checker/minimap2_mapped
rm -r hmp_coverage_checker/reads_mapped
rm -r hmp_coverage_checker/bowtie2_mapped
rm -r hmp_coverage_checker/minimap2_mapped
rm hmp_coverage_checker/assembl*
```

### The key steps here are:

1. Read in all kreports/kaiju table and combine them to get the genomes that we’ll need
    - Relevant options here are ```--read_lim``` and ```--read_mean```
2. Download all genomes
    - Relevant options here are ```--species```, ```--all_domains```, ```--representative_only```, ```--assembly_folder``` and ```--genome_dir```
3. Extract the reads for each taxonomy ID
    - Relevant option here is ```--duplicate_check```
4. Combine the files for each taxonomy ID (across multiple samples for the sample groupings)
    - Relevant options here are ```--grouped_samples_only``` and ```--no_grouped_samples```
5. Run Bowtie2/Minimap2
    - Relevant options here are ```--bowtie2_db_dir```, ```--bowtie2_setting``` and ```--coverage_program```
6. Get the coverage and mapping of reads across the genomes - this is the step where we look at where each read starts and ends on the reference genome
    - Relevant options here are ```--skip_coverage```, ```--mapq_threshold``` and ```--identity_threshold```. Note that this is needed for plotting coverage so if you use ```--skip_coverage``` then you will need to rerun if you want to plot coverage.
7. Collate the output
8. Optional clean-up of intermediate files
    - Relevant option here is ```--skip_cleanup``` - this means that text files including some of the intermediate commands to be run will not be removed. This may be useful if something isn't working and you are trying to troubleshoot

### All options:

The default as well as whether the argument is required is indicated for each.

- ```--processors``` (default: 1) - the number of processors to use for running coverage checker
- ```--fastq_dir``` (required) - directory containing fastq files
- ```--kraken_kreport_dir``` (either this or kaiju_table is required) - directory containing kraken2 kreport files
- ```--kraken_outraw_dir``` (either this or kaiju_outraw_dir is required) - directory containing kraken2 outraw files
- ```kaiju_table``` (either this or kraken_kreport_dir is required) - file containing collated kaiju2table results
- ```kaiju_outraw_dir``` (either this or kraken_outraw_dir is required) - directory containing kaiju outraw files
- ```--output_dir``` (required) - directory to save output files to. This will be created if it doesn't already exist
- ```--genome_dir``` (default: `output_dir/genomes`) - directory to download genome files to. If a file already exists in this folder with the name that will be used for downloading a genome, it won't be downloaded. This can save a lot of space and time if you will be downloading a lot of genomes or will be running coverage checker with different sets of data. The default is for genomes to be downloaded to a folder called `genomes` in `output_dir`
- ```--bowtie2_dir``` (default: `output_dir/bowtie2_db`) - directory to save Bowtie2 database files to. If all of the relevant Bowtie2 files already exist in this folder with the expected name, they won't be recreated. As above, this can save time and space. The default is for Bowtie2 databases to be created in a folder called `bowtie2_db` in `output_dir`
- ```--read_lim``` (default: 0) - Look at all taxa with > this number of reads mapped by Kraken
- ```--read_mean``` (default: 0) - Look at all taxa with > this number of mean reads mapped by Kraken within sample groupings
- ```--assembly_folder``` (default: ```output_dir```) - The folder containing the assembly summaries for bacteria and archaea
- ```--sample_metadata``` (required) - Location of the sample metadata file. It is expected that this will be a CSV (comma separated) file with a header and two columns. The first column contains sample names and the second contains the sample groupings
- ```--species``` (optional) - Location of the species file. An optional file containing a list of taxonomy ID's or species names to include
- ```--project_name``` (required) - Name of this project - this will be used for the grouping containing all samples
- ```--rerun``` (default: False) - If this flag is added, it will re-run everything regardless of whether the folder and a checkpoint already exist. The default behaviour is to rerun from whichever checkpoint was last saved
- ```--all_domains``` (default: False) - The default for coverage checker is for only the genomes of prokaryotes to be downloaded and checked. If you'd like to include all genomes then add this flag
- ```--representative_only``` (default: False) - The default for coverage checker is to use all genomes. If you'd like to limit the checking to only representative and reference genomes then add this flag
- ```--skip_coverage``` (default: False) - Whether to skip getting coverage for all reads across the genomes. This can take a little while, so you can skip it if you don't think that this output is useful to you
- ```--skip_cleanup``` (default: False) - If you want to skip the cleanup. This will keep the intermediate files containing some of the commands run, e.g. for making bowtie2 databases. They may be helpful if you're trying to troubleshoot issues
- ```--bowtie2_setting``` (default: sensitive) - The default bowtie2 setting to use. Options are very-fast, fast, sensitive or very-sensitive. Default is sensitive (same as Bowtie2 default)
- ```-duplicate_check``` (default: True) - If you want to run the check for duplicates within the fastq files. Note that this step can take a while if you have a lot of samples - it was mainly added because you'll get some weird results if you have duplicate reads in your files. This can happen if you rerun coverage checker using the same output folder
- ```--grouped_samples_only``` (default: False) - If you only want to run coverage checker with the grouped samples (i.e. by metadata variable or overall). The default is to run coverage checker individually on each sample, but if you only want the overall results, it will save on computation time to run coverage checker with this option
- ```--no_grouped_samples``` (default: False) - If you only want to run coverage checker on the individual samples. The default is to run coverage checker individually on each sample as well as on the groups
- ```--coverage_program``` (default: Bowtie2) - Which of the programs to use for getting coverage across the genome. Options: `Bowtie2`, `Minimap2`, `Both`
- ```--mapq_threshold``` (default: None) - The threshold to use to determine coverage within the genomes. Note that this is not used if you have set `--skip_coverage`. If this is not set, the default within Bowtie2/Minimap2 is used
- ```--identity_threshold``` (default: None) - The threshold to use to determine coverage within the genomes. Note that this is not used if you have set `--skip_coverage`. If this is not set, the default within Bowtie2/Minimap2 is used

## Estimating the amount of storage space needed

Genome Coverage Checker will create quite a lot of intermediate files. As it starts running, it will tell you how many samples and how many taxa it will be running on. You can use this to calculate some approximate sizes needed if you are worried:
- Genome fasta files ~5MB per genome (based on average bacterial genome size; e.g. E. coli = 5.7 MB unzipped, XX MB zipped)
- Genome bowtie2 files ~10-20MB per genome (based on average bacterial genome size; e.g. E. coli = 16.3 MB)
- Reads mapped: size of unzipped fastq files x average proportion of reads classified x 3
- Bowtie2 mapped: size of unzipped fastq files x average proportion of reads classified x ~3.75 with default settings
- Minimap2 mapped: size of unzipped fastq files x average proportion of reads classified x ~1 with default settings

If you wanted to save space, you could run the initial steps to generate the combined kreport and then run the taxa in batches using the `--species` option for giving a list of taxonomy ID's/species names. 

The storage necessary for the example above (with no read limit and ~40% classified) is:
- Unzipped fastq files: 112.9 MB
- Genomes: 1.37 GB
- Bowtie2 databases: 5.35 GB
- `reads_mapped`: 138.4 MB
- `bowtie2_mapped`: 163.4 MB
- `coverage`: 31.1 MB
- All files/folders within `--output_dir` (i.e. including `reads_mapped`, `bowtie2_mapped` and `coverage`): 413.1 MB

You will also need ~190 MB for the bacterial and archaeal assembly summaries, but these files are deleted at the end as long as ```skip_cleanup``` isn't set.