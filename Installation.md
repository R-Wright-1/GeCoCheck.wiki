We have not yet packaged up all of the other programs needed.

First, create a new environment:
```
conda create -n coverage_checker python==3.13
conda activate coverage_checker
```

## Version 0.0.4-beta

Install the necessary packages:
```
pip install setuptools==66.1.1
conda install conda-forge::pandas conda-forge::matplotlib conda-forge::biopython bioconda::samtools bioconda::bowtie2 bioconda::minimap2
```

Get the Genome Coverage Checker code and install this:
```
git clone https://github.com/R-Wright-1/genome_coverage_checker
cd genome_coverage_checker
pip install --editable .
```