<p align="center">
  <img src="https://github.com/user-attachments/assets/5e06da2b-70d1-4851-9082-85f7569564bf" alt="image" width="300" />
</p>


***


## Contents

* [Introduction/purpose](#Genome-Coverage-Checker-Introduction/purpose)
* [Installation of Genome Coverage Checker](#Installation-of-Genome-Coverage-Checker)
* [Usage of Genome Coverage Checker](#Usage-of-Genome-Coverage-Checker)
* [Output from Genome Coverage Checker](#Output-from-genome-coverage-checker)
* [Plotting Genome Coverage Checker results](#Plotting-Genome-Coverage-Checker-results)

# Genome Coverage Checker Introduction/purpose

In metagenomic analyses of microbiomes, one of the first steps is often the taxonomic classification of reads by comparison to a database of reference genomes. For samples from environments not represented well in databases, many taxonomic classifiers incorrectly identify very few microbial taxa. Lots of taxonomic classifiers also underestimate the already low diversity in low microbial biomass samples with high host contamination. In contrast, Kraken2 – one of the most used metagenomic taxonomic classification tools – identifies hundreds to thousands of microbial taxa in these samples. However, many of these taxa are likely to be false positives, for example, we have frequently found *Mycobacterium tuberculosis* in blood samples from healthy humans. Increasing the confidence threshold used by Kraken2 increases precision in simulated, mock, and human microbiome samples from well-characterized body sites. However, for environmental samples or those with low microbial biomass, e.g., tumour samples, this often results in most or all of the reads remaining unclassified, and its unclear whether this is because those taxa aren’t present, or because these taxa aren’t well represented in reference databases.

<img width="850" alt="image" src="https://github.com/user-attachments/assets/44a4ff6a-2f39-4abb-a565-316707935017" />

We have developed a method - Genome Coverage Checker - that verifies the taxa identified by Kraken2 by mapping the classified reads to representative genomes of these taxa and calculating several metrics that indicate the likelihood of a taxon being present. 

At the moment, I've provided some "bare bones" installation and usage instructions, but you can expect these to improve in the future as I finalise things!

### Other packages used

Genome Coverage Checker wraps several tools, all of which should also be cited if you use Genome Coverage Checker in your research:
- [Pandas](https://pandas.pydata.org/)
- [Biopython](https://biopython.org/docs/latest/index.html)
- [Bowtie2](https://github.com/BenLangmead/bowtie2)
- [QUAST](https://github.com/ablab/quast)
- [Samtools](https://www.htslib.org/)
- [KrakenTools](https://github.com/jenniferlu717/KrakenTools)
- [matplotlib](https://matplotlib.org/stable/) (if you make the genome coverage plots)

# Installation of Genome Coverage Checker

```
conda create -n coverage_checker
conda activate coverage_checker
pip install setuptools==66.1.1
conda install anaconda::pandas conda-forge::biopython bioconda::samtools bioconda::bowtie2

wget https://github.com/ablab/quast/releases/download/quast_5.3.0/quast-5.3.0.tar.gz
tar xvzf quast-5.3.0.tar.gz
cd quast-5.3.0
./setup.py install

cd ..
git clone --single-branch -b v0.0.2-beta https://github.com/R-Wright-1/genome_coverage_checker
cd genome_coverage_checker
pip install --editable .
```

# Usage of Genome Coverage Checker

Before running Genome Coverage Checker, we're expecting that you've run Kraken2 on your samples and have four key things:
- Unzipped fastq files with ```.fastq``` file extension (a single merged file containing forward and reverse reads for each sample)
- Kraken2 kreport files with ```.kreport``` file extension
- Kraken2 raw outputs with ```.kraken``` file extension
- Metadata file containing sample names in one column (it is expected that these will be the same for each of the file names with their respective extensions) and the grouping in the second column

You can find examples of all of these in the example_data folder. These came from the [Human Microbiome Project]() and we subsampled them for a previous workshop to have 25,000 paired reads in each sample. You can find more information on these samples [here](https://ibdmdb.org/downloads/html/products_MGX_2017-08-12.html) and [here](https://ibdmdb.org/results), but we used a small Kraken2 database for taxonomic classification.  

Basic usage with multiple samples:
```
coverage_pipeline.py \
            --processors 6 \
            --fastq_dir example_data/fastq_dir \
            --kraken_kreport_dir example_data/kraken2_kreport_dir \
            --kraken_outraw_dir example_data/kraken2_outraw_dir \
            --output_dir hmp_coverage_checker \
            --genome_dir genomes \
            --bowtie2_db_dir bowtie2_db \
            --sample_metadata sample_data_coverage_checker/mgs_metadata.csv \
            --project_name hmp_ibd \
            --read_lim 100
```
Note that on a M1 MacBook Air with 16GB RAM, this took ~15 minutes to run. The main output from this is in the example_data folder.

Some of the files created take up quite a lot of space. If you're happy with the output, go ahead and zip up/remove the intermediates that we won't need for plotting:
```
tar -czvf hmp_coverage_checker/QUAST.tar.gz hmp_coverage_checker/QUAST
tar -czvf hmp_coverage_checker/reads_mapped.tar.gz hmp_coverage_checker/reads_mapped
tar -czvf hmp_coverage_checker/bowtie2_mapped.tar.gz hmp_coverage_checker/bowtie2_mapped
rm -r hmp_coverage_checker/reads_mapped
rm -r hmp_coverage_checker/bowtie2_mapped
rm -r hmp_coverage_checker/QUAST
rm hmp_coverage_checker/assembl*
```

### The key steps here are:

1. Read in all kreports and combine them to get the genomes that we’ll need
    - Relevant options here are ```--read_lim``` and ```--read_mean```
2. Download all genomes
    - Relevant options here are ```--species```, ```--all_domains```, ```--representative_only``` and ```--genome_dir```
3. Extract the reads for each taxonomy ID
4. Combine the files for each taxonomy ID (across multiple samples for the sample groupings)
5. Run QUAST
6. Make bowtie2 databases & run bowtie2 for all taxonomy ID’s
    - Relevant options here are ```--skip_bowtie2``` if only the QUAST output is wanted and ```--bowtie2_dir```
7. Get the coverage and mapping of reads across the genomes - this is the step where we look at where each read starts and ends on the reference genome (it can be quite intensive)
    - Relevant option here is ```--skip_coverage``` if this output isn't needed/wanted. Note that it will be needed for plotting coverage (this is a script that I'll be adding soon)
8. Collate the output
9. Optional clean-up of intermediate files
    - Relevant option here is ```--skip_cleanup``` - this means that text files including some of the intermediate commands to be run will not be removed. This may be useful if something isn't working and you are trying to troubleshoot

### All options:

- ```--processors``` - the number of processors to use for running coverage checker
- ```--sample_dir``` - directory containing fastq and kraken files. If this is set, it will overwrite any options set for fastq_dir, kraken_kreport_dir, kraken_outraw_dir, output_dir
- ```--fastq_dir``` - directory containing fastq files
- ```--kraken_kreport_dir``` - directory containing kraken2 kreport files
- ```--kraken_outraw_dir``` - directory containing kraken2 outraw files
- ```--output_dir``` - directory to save output files to. This will be created if it doesn't already exist
- ```--genome_dir``` - directory to download genome files to. If a file already exists in this folder with the name that will be used for downloading a genome, it won't be downloaded. This can save a lot of space and time if you will be downloading a lot of genomes or will be running coverage checker with different sets of data. The default is for genomes to be downloaded to a folder called `genomes` in `output_dir`
- ```--bowtie2_dir``` - directory to save Bowtie2 database files to. If all of the relevant Bowtie2 files already exist in this folder with the expected name, they won't be recreated. As above, this can save time and space. The default is for Bowtie2 databases to be created in a folder called `bowtie2_db` in `output_dir`
- ```--read_lim``` - Look at all taxa with > this number of reads mapped by Kraken (default: 0)
- ```--read_mean``` - Look at all taxa with > this number of mean reads mapped by Kraken within sample groupings (default: 0)
- ```--assembly_folder``` - The folder containing the assembly summaries for bacteria and archaea (default: these will be saved to the ```output_dir```/```sample_dir```, whichever is set)
- ```--sample_metadata``` - Location of the sample metadata file. It is expected that this will be a CSV (comma separated) file with a header and two columns. The first column contains sample names and the second contains the sample groupings
- ```--species``` - Location of the species file. An optional file containing a list of taxonomy ID's or species names to include
- ```--project_name``` - Name of this project - this will be used for the grouping containing all samples
- ```--rerun``` - If this flag is added, it will re-run everything regardless of whether the folder and a checkpoint already exist. The default behaviour is to rerun from whichever checkpoint was last saved
- ```--all_domains``` - The default for coverage checker is for only the genomes of prokaryotes to be downloaded and checked. If you'd like to include all genomes then add this flag
- ```--representative_only``` - The default for coverage checker is to use all genomes. If you'd like to limit the checking to only representative and reference genomes then add this flag
- ```--skip_bowtie2``` - Whether to skip bowtie2 mapping. Default is to run bowtie2, but bowtie2 can be difficult to install on a mac so add this flag if you don't want to install bowtie2
- ```--skip_coverage``` - Whether to skip getting coverage for all reads across the genomes. This can take a little while, so you can skip it if you don't think that this output is useful to you
- ```--skip_cleanup``` - If you want to skip the cleanup. This will keep the intermediate files containing some of the commands run, e.g. for making bowtie2 databases. They may be helpful if you're trying to troubleshoot issues
- ```--sample_name``` - The sample name if running with a single sample instead of multiple

# Output from Genome Coverage Checker

The key output files are:
- ```coverage_checker_output.tsv``` - This is the main output file that tells you about how many of the reads that Kraken2 assigned to each species have been mapped by either QUAST or Bowtie2. Each row is for a sample (or sample group) and a taxonomy ID. The columns are:
    - ```Sample``` - the sample name or sample grouping (from the metadata). If this is a sample grouping, all of the reads mapping to this taxonomy ID from all of the included samples have been used for this
    - ```taxid``` - NCBI taxonomy ID for this species
    - ```Species name``` - species name for this species
    - ```Reference genome length (bp)``` - length of the reference genome for this species (this is taken from the QUAST output)
    - ```Kraken reads assigned``` - number of reads that Kraken2 assigned to this species (note that this also includes reads that were assigned below the species level)
    - ```Expected length (bp)``` - expected coverage calculated by multiplying the number of reads that Kraken2 assigned by 150bp (expected read length)
    - ```QUAST reads mapped``` - number of reads that QUAST has mapped on to the genome (this is taken from the QUAST output by subtracting the number of unaligned reads from the number of reads)
    - ```QUAST genome fraction (%)``` - fraction of the reference genome that is present in the Kraken2-assigned reads (this is taken from the QUAST output)
    - ```QUAST duplication ratio``` - genome duplication ratio (this is taken from the QUAST output)
    - ```QUAST aligned length``` - length of alignment on genome (this is taken from the QUAST output)
    - ```QUAST identity of mapped reads (%)``` - the mean identity of all reads that could be mapped to the genome (this will only be present if the ```skip_coverage``` option is NOT added)
    - ```Bowtie2 reads mapped``` - number of reads that Bowtie2 has mapped on to the genome (this is taken by counting the the number of reads that Bowtie2 has aligned to the genome; this will only be present if the ```skip_bowtie2``` option is NOT added)
    - ```Proportion kraken reads mapped with QUAST``` - proportion of reads that were initially assigned to this species by Kraken2 that have been verified by mapping to the genome by QUAST
    - ```Proportion kraken reads mapped with Bowtie2``` - proportion of reads that were initially assigned to this species by Kraken2 that have been verified by mapping to the genome by Bowtie2 (this will only be present if the ```skip_bowtie2``` option is NOT added)
- ```no_genome.txt``` - this file lets you know if there were any genomes that were unable to be downloaded. If you want to troubleshoot why this may be, try adding the ```skip_cleanup``` flag and looking for the genome download commands
- ```checkpoint.txt``` - this tells you which checkpoint was reached. If it says '10_cleanup', then this means that everything was completed successfully
- ```*_combined_kreport.csv``` - this shows the collated output from all of the Kraken2 kreports
- Other:
    - ```args.pickle``` - pickle (python package) file containing all command line arguments given for this run
    - ```assembly_summary_*.txt``` - the NCBI assembly summar(ies) that were downloaded
    - ```assemblies_using.csv``` - the combined NCBI assembly summaries that were used to select genomes from
    - ```bowtie2_db``` - folder containing Bowtie2-formatted databases for all downloaded genomes
    - ```bowtie2_mapped``` - folder containing reads from samples that were mapped by Bowtie2 onto reference genomes. Note that Bowtie2 creates ```.sam``` files that are then converted to ```.bam``` files and then ```.fasta``` files
    - ```coverage``` - details of read start and end points and identity to the reference genome for each sample/taxonomy ID combination
    - ```genomes``` - folder containing all downloaded genomes
    - ```QUAST``` - folder containing all QUAST output folders for all sample/taxonomy ID combinations
    - ```reads_mapped``` - reads extracted by ```extract_kraken_reads_modified.py``` (this is modified from [KrakenTools](https://github.com/jenniferlu717/KrakenTools)) belonging to each taxonomy ID within each sample

Other metrics that may be of interest:
- Expected genome fraction (%) - this can be calculated by multiplying the number of reads that Kraken2 assigned by the length of reads (in bp) and then dividing this by the reference genome length and converting it to a percentage (*i.e.*, ((```Kraken reads assigned``` x ```read_length (bp)```) / ```Reference genome length (bp)) x 100```
- Expected:actual ratio - the ratio between the expected genome fraction and the actual genome fraction present. If coverage of Kraken2-assigned reads is fairly uniform across the genome, this will be approaching 1. Low numbers indicate that reads may be clustered in some areas of the genome

# Plotting Genome Coverage Checker results

Genome Coverage Checker results can be plotted using the ```plot_coverage.py``` script. There are a couple of different options for running this, but you must have run coverage checker *without* the ```skip_coverage``` option. 

You can choose to run the plotting script in a sample-centric or a taxon-centric way. With the example data as run above, this would look like this:

#### Taxon-centric

So if we want to look at taxonomy ID's 39491, 821 and 357276 across all samples:
```
plot_coverage.py \
            --running taxon \
            --project_folder hmp_coverage_checker \
            --taxid 39491,821,357276
```
Files created: 
<details>
   <summary>39491 Agathobacter rectalis.png</summary>
   
<p align="center">
  <img src="https://github.com/user-attachments/assets/348964fd-7374-44cf-b45d-9eefed7aacc0" alt="image" width="1200" />
</p>

</details>
<details>
   <summary>821 Phocaeicola vulgatus.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4be56545-cbd6-48e9-9308-2d1353e4476c" alt="image" width="1200" />
</p>

</details>
<details>
   <summary>357276 Phocaeicola dorei.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/47efd56c-094a-44cb-9187-b7db880b2857" alt="image" width="1200" />
</p>

</details>

Or if we wanted to look at taxonomy ID 165179 in only the sample groupings hmp_ibd, CD and nonIBD:
```
plot_coverage.py \
            --running taxon \
            --samples hmp_ibd,CD,nonIBD \
            --project_folder hmp_coverage_checker \
            --taxid 165179
```
File created:
<details>
   <summary>165179 Segatella copri.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/6f99202c-6335-4d5f-9fc4-498ed015f68f" alt="image" width="1200" />
</p>

</details>

Note that with the way that this was run with the metadata table above, CD and nonIBD are our two metadata groupings, each with six samples, while hmp_ibd contains reads from all samples. 

#### Sample-centric

Plot the top 20 taxa (by the number of reads that Kraken assigned to them) in the overall grouping hmp_ibd:
```
plot_coverage.py \
            --running sample \
            --top_taxa 20 \
            --project_folder hmp_coverage_checker \
            --samples hmp_ibd
```
File created:
<details>
   <summary>hmp_ibd_kraken_top20.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/d2bfb96a-624a-4419-a8ef-f2e933419b74" alt="image" width="1200" />
</p>

</details>

Plot the top 15 taxa (by the QUAST genome fraction) in the overall grouping hmp_ibd:
```
plot_coverage.py \
            --running sample \
            --top_taxa 15 \
            --sort_by genome_fraction \
            --project_folder hmp_coverage_checker \
            --samples hmp_ibd
```
File created:
<details>
   <summary>hmp_ibd_genome_fraction_top15.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/9406df91-ab00-43ce-b79c-692c31bb95b9" alt="image" width="1200" />
</p>

</details>

Plot the top 30 taxa (by the proportion of Kraken2 reads that QUAST mapped to the genome) in the overall grouping hmp_ibd:
```
plot_coverage.py \
            --running sample \
            --top_taxa 30 \
            --sort_by QUAST \
            --project_folder hmp_coverage_checker \
            --samples hmp_ibd
```
File created: 
<details>
   <summary>hmp_ibd_QUAST_top30.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/20c08300-6173-4b50-b1d1-676784e91362" alt="image" width="1200" />
</p>

</details>

Plot only the taxonomy ID's 39491,821 and 357276 in the overall grouping hmp_ibd and in the sample MSM79HA3:
```
plot_coverage.py \
            --running sample \
            --project_folder hmp_coverage_checker \
            --samples hmp_ibd,MSM79HA3 \
            --taxid 39491,821,357276
```
Files created:
<details>
   <summary>hmp_ibd.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ea9f6af3-8f24-4104-a034-89c4e81008eb" alt="image" width="1200" />
</p>

</details>
<details>
   <summary>MSM79HA3.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/5bc3783c-b10b-4613-8e41-575b693c021c" alt="image" width="1200" />
</p>

</details>

### All options:

- ```--running``` - whether to run in sample-centric or taxon-centric mode (options: ```taxon```/```sample```).
- ```---taxid``` - Which taxonomy ID's to plot. This can be a single taxonomy ID or a list separated by commas (e.g. ```980563,622,2949971``` or ```562```). This can be used in both running modes. 
- ```--samples``` - Which sample(s) to plot. This can be a single sample name or a list separated by commas (e.g. Sample1,Sample2,Sample3). This can be used in both running modes.
- ```--top_taxa``` - How many taxa to plot (only used for sample-centric mode).
- ```--sort_by``` - How to determine which are the top taxa (options: ```genome_fraction```/```kraken```/```QUAST```/```bowtie2``` corresponding to the columns ```QUAST genome fraction (%)```/```Kraken reads assigned```/```Proportion kraken reads mapped with QUAST```/```Proportion kraken reads mapped with Bowtie2```, respectively, in the coverage checker output). Note that if you choose QUAST/bowtie2 and ran coverage checker without a read limit then this may not be very helpful (only used for sample-centric mode). 
- ```--project_folder``` - The folder containing the coverage checker output. It is expected that this contains coverage_checker_output.tsv and the coverage folder at a minimum.
- ```--dpi``` - The dpi to save the figures with. Note that this may need to be reduced if plotting a large number of taxa or samples.
- ```--granularity``` - Used as the interval for plotting coverage. Default is 1000. Decreasing this will slow down plotting time but increase accuracy, and increasing it will speed it up and decrease accuracy.
***
