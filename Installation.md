# Installation of Genome Coverage Checker

```
conda create -n coverage_checker
conda activate coverage_checker
pip install setuptools==66.1.1
conda install anaconda::pandas conda-forge::biopython bioconda::samtools bioconda::bowtie2 condaforge::matplotlib

wget https://github.com/ablab/quast/releases/download/quast_5.3.0/quast-5.3.0.tar.gz
tar xvzf quast-5.3.0.tar.gz
cd quast-5.3.0
./setup.py install

cd ..
git clone --single-branch -b v0.0.2-beta https://github.com/R-Wright-1/genome_coverage_checker
cd genome_coverage_checker
pip install --editable .
```