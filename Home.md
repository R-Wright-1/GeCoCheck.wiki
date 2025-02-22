# Genome Coverage Checker introduction/purpose

<p align="center">
  <img src="https://github.com/user-attachments/assets/5e06da2b-70d1-4851-9082-85f7569564bf" alt="image" width="300" />
</p>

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

You can find examples of all of these in the example_data folder. 

Basic usage with multiple samples:
```
coverage_pipeline.py \
            --processors 6 \
            --fastq_dir example_data/fastq_dir \
            --kraken_kreport_dir example_data/kraken_kreport_dir \
            --kraken_outraw_dir example_data/kraken_outraw_dir \
            --output_dir test
            --sample_metadata example_data/metadata.csv \
            --project_name cancer
```
Note that on a M1 MacBook Air with 16GB RAM, this took <5 minutes to run.

### The key steps here are:

1. Read in all kreports and combine them to get the genomes that we’ll need
    - Relevant options here are ```--read_lim``` and ```--read_mean```
2. Download all genomes
    - Relevant options here are ```--species```, ```--all_domains``` and ```--representative_only```
3. Extract the reads for each taxonomy ID
4. Combine the files for each taxonomy ID (across multiple samples for the sample groupings)
5. Run QUAST
6. Make bowtie2 databases & run bowtie2 for all taxonomy ID’s
    - Relevant option here is ```--skip_bowtie2``` if only the QUAST output is wanted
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

# Output from genome coverage checker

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