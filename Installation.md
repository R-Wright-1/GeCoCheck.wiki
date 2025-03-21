We have not yet packaged up all of the other programs needed.

First, create a new environment:
```
conda create -n coverage_checker
conda activate coverage_checker
```

## Version 0.0.2-beta

Install the necessary packages:
```
pip install setuptools==66.1.1
conda install anaconda::pandas conda-forge::biopython bioconda::samtools bioconda::bowtie2 condaforge::matplotlib 
```


Download and install [QUAST](https://github.com/ablab/quast) (this shows v5.3.0, which was the current version at the time of writing. Using the latest version should be fine):
```
wget https://github.com/ablab/quast/releases/download/quast_5.3.0/quast-5.3.0.tar.gz
tar xvzf quast-5.3.0.tar.gz
cd quast-5.3.0
./setup.py install
cd ..
```


Get the Genome Coverage Checker code and install this:
```
wget https://github.com/R-Wright-1/genome_coverage_checker/archive/refs/tags/v0.0.2-beta.tar.gz
tar -xvf v0.0.2-beta.tar.gz
cd genome_coverage_checker-0.0.2-beta
pip install --editable .
rm v0.0.2-beta.tar.gz 
```

## Version 0.0.3-beta

This version will take up much less disk space to run, but I haven't fully updated the wiki tutorials for it yet. It also doesn't require QUAST.

Install the necessary packages:
```
pip install setuptools==66.1.1
conda install anaconda::pandas conda-forge::biopython bioconda::samtools bioconda::bowtie2 condaforge::matplotlib bioconda::minimap2
```

Get the Genome Coverage Checker code and install this:
```
git clone https://github.com/R-Wright-1/genome_coverage_checker
cd genome_coverage_checker
pip install --editable .
```