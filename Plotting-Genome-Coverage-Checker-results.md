Genome Coverage Checker results can be plotted using the ```plot_coverage.py``` script. There are a couple of different options for running this, but you must have run coverage checker *without* the ```skip_coverage``` option. 

## Prerequisites

Before running the plotting script, you must have run the `coverage_pipeline.py` script (see [this page](https://github.com/R-Wright-1/genome_coverage_checker/wiki/Usage-of-Genome-Coverage-Checker) for more details). 

You will give the ```plot_coverage.py``` script the output folder from your Genome Coverage Checker run, and it will use the `output_dir/coverage_checker_output.tsv` file as well as the individual files within the `output_dir/coverage` folder. If you have moved files since running Genome Coverage Checker then this plotting script may not work. 

## Running the plotting script

You can choose to run the plotting script in a sample-centric or a taxon-centric way. With the example data as run in the Usage example, this would look like this:

## Taxon-centric

### So if we want to look at taxonomy ID's 39491, 821 and 357276 across all samples:
```
plot_coverage.py \
            --running taxon \
            --project_folder hmp_coverage_checker \
            --taxid 39491,821,357276
```
**Files created:**
<details>
   <summary>39491 Agathobacter rectalis Bowtie2.png</summary>

<p align="center">

<img width="1200" alt="39491 Agathobacter rectalis Bowtie2" src="https://github.com/user-attachments/assets/e934de79-f19a-45c5-976e-ae2ec444f362" />

</p>

</details>
<details>
   <summary>821 Phocaeicola vulgatus Bowtie2.png</summary>

<p align="center">
  
<img width="1200" alt="821 Phocaeicola vulgatus Bowtie2" src="https://github.com/user-attachments/assets/52d83c57-62d1-460b-a643-d10b2cc1cfae" />

</p>

</details>
<details>
   <summary>357276 Phocaeicola dorei Bowtie2.png</summary>

<p align="center">
  
<img width="1200" alt="357276 Phocaeicola dorei Bowtie2" src="https://github.com/user-attachments/assets/2758f820-86e2-4103-8463-eea0f1ac181a" />

</p>

</details>

### Or if we wanted to look at taxonomy ID 165179 in only the sample groupings hmp_ibd, CD and nonIBD:
```
plot_coverage.py \
            --running taxon \
            --samples hmp_ibd,CD,nonIBD \
            --project_folder hmp_coverage_checker \
            --taxid 165179
```
**File created:**
<details>
   <summary>165179 Segatella copri Bowtie2.png</summary>

<p align="center">
  
<img width="1200" alt="165179 Segatella copri Bowtie2" src="https://github.com/user-attachments/assets/ef32161e-9bde-413c-a951-da1ebf42a01a" />

</p>

</details>

Note that with the way that this was run with the metadata table above, CD and nonIBD are our two metadata groupings, each with six samples, while hmp_ibd contains reads from all samples. By default, it has plotted the results from Bowtie2, but we could rerun the last one specifying that it should use Minimap2 results.

```
plot_coverage.py \
            --running taxon \
            --samples hmp_ibd,CD,nonIBD \
            --project_folder hmp_coverage_checker \
            --taxid 165179
```
**File created:**
<details>
   <summary>165179 Segatella copri Minimap2.png</summary>

<p align="center">
  
<img width="1200" alt="165179 Segatella copri Minimap2" src="https://github.com/user-attachments/assets/38e667dc-fca8-4c2a-9f97-a61c80f59e65" />

</p>

</details>


## Sample-centric

### Plot the top 20 taxa (by the number of reads that Kraken assigned to them) in the overall grouping hmp_ibd:
```
plot_coverage.py \
            --running sample \
            --top_taxa 20 \
            --project_folder hmp_coverage_checker \
            --samples hmp_ibd
```
**File created:**
<details>
   <summary>hmp_ibd_kraken_top20 Bowtie2.png</summary>

<p align="center">
  <img width="1200" alt="hmp_ibd_kraken_top20 Bowtie2" src="https://github.com/user-attachments/assets/ffdb720f-86cf-49cd-abfe-3e24cecda00a" />
</p>

</details>

### Plot the top 15 taxa (by the Bowtie2 genome fraction) in the overall grouping hmp_ibd:
```
plot_coverage.py \
            --running sample \
            --top_taxa 15 \
            --sort_by genome_fraction \
            --project_folder hmp_coverage_checker \
            --samples hmp_ibd
```
**File created:**
<details>
   <summary>hmp_ibd_genome_fraction_top15 Bowtie2.png</summary>

<p align="center">

  <img width="1200" alt="hmp_ibd_genome_fraction_top15 Bowtie2" src="https://github.com/user-attachments/assets/345ab76d-e487-43f3-9789-7a6f6df7e6b5" />

</p>

</details>

### Plot the top 30 taxa (by the proportion of Kraken2 reads that QUAST mapped to the genome) in the overall grouping hmp_ibd:
```
plot_coverage.py \
            --running sample \
            --top_taxa 30 \
            --sort_by minimap2 \
            --project_folder hmp_coverage_checker \
            --samples hmp_ibd \
            --coverage_program Minimap2
```
**File created:**
<details>
   <summary>hmp_ibd_minimap2_top30 Minimap2.png</summary>

<p align="center">
  
<img width="1200" alt="hmp_ibd_minimap2_top30 Minimap2" src="https://github.com/user-attachments/assets/8f3e6de8-4b31-4e92-8956-43cc3abe31b4" />

</p>

</details>

### Plot only the taxonomy ID's 39491,821 and 357276 in the overall grouping hmp_ibd and in the sample MSM79HA3:
```
plot_coverage.py \
            --running sample \
            --project_folder hmp_coverage_checker \
            --samples hmp_ibd,MSM79HA3 \
            --taxid 39491,821,357276
```
**Files created:**
<details>
   <summary>hmp_ibd Bowtie2.png</summary>

<p align="center">
  
<img width="1200" alt="hmp_ibd Bowtie2" src="https://github.com/user-attachments/assets/4d6a4933-4212-4478-805f-285c7a4aa177" />

</p>

</details>
<details>
   <summary>MSM79HA3 Bowtie2.png</summary>

<p align="center">

  <img width="1200" alt="MSM79HA3 Bowtie2" src="https://github.com/user-attachments/assets/9bbd4e96-4241-4b7d-a966-7fb063d3351a" />

</p>

</details>

## All options:

- ```--running``` - whether to run in sample-centric or taxon-centric mode (options: ```taxon```/```sample```).
- ```---taxid``` - Which taxonomy ID's to plot. This can be a single taxonomy ID or a list separated by commas (e.g. ```980563,622,2949971``` or ```562```). This can be used in both running modes. 
- ```--top_taxa``` - How many taxa to plot (only used for sample-centric mode).
- ```--coverage_program``` - Which of the programs to use for plotting coverage across the genome. Default is Bowtie2 (options: ```Minimap2```/```Bowtie2```/```Both```).
- ```--sort_by``` - How to determine which are the top taxa. Note that if you choose minimap2/bowtie2 and ran coverage checker without a read limit then this may not be very helpful (options: ```genome_fraction```/```kraken```/```minimap2```/```bowtie2```).
- ```--project_folder``` - The folder containing the coverage checker output. It is expected that this contains coverage_checker_output.tsv and the coverage folder at a minimum.
- ```--dpi``` - The dpi to save the figures with. Note that this may need to be reduced if plotting a large number of taxa or samples.
- ```--granularity``` - Used as the interval for plotting coverage. Default is 1000. Decreasing this will slow down plotting time but increase accuracy, and increasing it will speed it up and decrease accuracy.
- ```--samples``` - Which sample(s) to plot. This can be a single sample name or a list separated by commas (e.g. Sample1,Sample2,Sample3). This can be used in both running modes.
