<p align="center">
  <img src="https://github.com/user-attachments/assets/5e06da2b-70d1-4851-9082-85f7569564bf" alt="image" width="300" />
</p>


***


## Contents

* [Introduction/purpose](#Genome-Coverage-Checker-Introduction/purpose)
* [Installation of Genome Coverage Checker](https://github.com/R-Wright-1/genome_coverage_checker/wiki/Installation)
* [Usage of Genome Coverage Checker](https://github.com/R-Wright-1/genome_coverage_checker/wiki/Usage-of-Genome-Coverage-Checker)
* [Output from Genome Coverage Checker](https://github.com/R-Wright-1/genome_coverage_checker/wiki/Output-from-Genome-Coverage-Checker)
* [Plotting Genome Coverage Checker results](https://github.com/R-Wright-1/genome_coverage_checker/wiki/Plotting-Genome-Coverage-Checker-results)

# Genome Coverage Checker Introduction/purpose

In metagenomic analyses of microbiomes, one of the first steps is often the taxonomic classification of reads by comparison to a database of reference genomes. For samples from environments not represented well in databases, many taxonomic classifiers incorrectly identify very few microbial taxa. Lots of taxonomic classifiers also underestimate the already low diversity in low microbial biomass samples with high host contamination. In contrast, Kraken2 – one of the most used metagenomic taxonomic classification tools – identifies hundreds to thousands of microbial taxa in these samples. However, many of these taxa are likely to be false positives, for example, we have frequently found *Mycobacterium tuberculosis* in blood samples from healthy humans. Increasing the confidence threshold used by Kraken2 increases precision in simulated, mock, and human microbiome samples from well-characterized body sites. However, for environmental samples or those with low microbial biomass, e.g., tumour samples, this often results in most or all of the reads remaining unclassified, and its unclear whether this is because those taxa aren’t present, or because these taxa aren’t well represented in reference databases.

<img width="850" alt="image" src="https://github.com/user-attachments/assets/44a4ff6a-2f39-4abb-a565-316707935017" />

We have developed a method - Genome Coverage Checker - that verifies the taxa identified by Kraken2 by mapping the classified reads to representative genomes of these taxa and calculating several metrics that indicate the likelihood of a taxon being present. 

At the moment, I've provided some installation and usage instructions, but you can expect these to improve in the future as I finalise things!

### Other packages used

Genome Coverage Checker wraps several tools, all of which should also be cited if you use Genome Coverage Checker in your research:
- [Pandas](https://pandas.pydata.org/)
- [Biopython](https://biopython.org/docs/latest/index.html)
- [Bowtie2](https://github.com/BenLangmead/bowtie2)
- [QUAST](https://github.com/ablab/quast)
- [Samtools](https://www.htslib.org/)
- [KrakenTools](https://github.com/jenniferlu717/KrakenTools)
- [matplotlib](https://matplotlib.org/stable/) (if you make the genome coverage plots)

***
