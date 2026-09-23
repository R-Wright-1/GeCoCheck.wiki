## Installation using yaml file from stable release

```
wget https://github.com/R-Wright-1/GeCoCheck/archive/refs/tags/v1.0.1.tar.gz
tar -xvf v1.0.1.tar.gz
cd GeCoCheck-1.0.1
conda env create -f coveragechecker-env.yaml
conda activate GeCoCheck-v1.0.1
pip install --editable .
```

## Manual installation/using latest available code on Github

First, create a new environment:
```
conda create -n GeCoCheck-v1.0.1-github python==3.13
conda activate GeCoCheck-v1.0.1-github
```

Install the necessary packages:
```
pip install setuptools==66.1.1
conda install conda-forge::pandas conda-forge::matplotlib conda-forge::biopython bioconda::samtools bioconda::bowtie2 bioconda::minimap2
```

Get the Genome Coverage Checker code and install this:
```
git clone https://github.com/R-Wright-1/GeCoCheck
cd GeCoCheck
pip install --editable .
```

## Check that everything is working with a test run

If you stay in the above folder, it has the example data folder already there. 
```
coverage_pipeline.py \
            --processors 12 \
            --sample_metadata example_data/mgs_metadata.csv \
            --project_name hmp_ibd \
            --fastq_dir example_data/fastq_dir \
            --kraken_kreport_dir example_data/kraken_kreport_dir \
            --kraken_outraw_dir example_data/kraken_outraw_dir \
            --output_dir hmp_coverage_checker \
            --coverage_program Both \
            --read_lim 100
```
At the end of this, you should have a folder called `hmp_coverage_checker` that contains all of the results. As it is running, it should tell you that it is running on 49 taxa and 13 samples. Using 12 threads, this took 199.8 seconds to run.

You can also check the plotting script:
```
plot_coverage.py \
            --running sample \
            --project_folder hmp_coverage_checker \
            --samples hmp_ibd,MSM79HA3 \
            --taxid 39491,821,357276

plot_coverage.py \
            --running taxon \
            --project_folder hmp_coverage_checker \
            --taxid 39491,821,357276
```