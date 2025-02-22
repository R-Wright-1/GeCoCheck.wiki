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