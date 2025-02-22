# Plotting Genome Coverage Checker results

Genome Coverage Checker results can be plotted using the ```plot_coverage.py``` script. There are a couple of different options for running this, but you must have run coverage checker *without* the ```skip_coverage``` option. 

You can choose to run the plotting script in a sample-centric or a taxon-centric way. With the example data as run above, this would look like this:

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
   <summary>165179 Segatella copri.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/6f99202c-6335-4d5f-9fc4-498ed015f68f" alt="image" width="1200" />
</p>

</details>

Note that with the way that this was run with the metadata table above, CD and nonIBD are our two metadata groupings, each with six samples, while hmp_ibd contains reads from all samples. 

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
   <summary>hmp_ibd_kraken_top20.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/d2bfb96a-624a-4419-a8ef-f2e933419b74" alt="image" width="1200" />
</p>

</details>

### Plot the top 15 taxa (by the QUAST genome fraction) in the overall grouping hmp_ibd:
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
   <summary>hmp_ibd_genome_fraction_top15.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/9406df91-ab00-43ce-b79c-692c31bb95b9" alt="image" width="1200" />
</p>

</details>

### Plot the top 30 taxa (by the proportion of Kraken2 reads that QUAST mapped to the genome) in the overall grouping hmp_ibd:
```
plot_coverage.py \
            --running sample \
            --top_taxa 30 \
            --sort_by QUAST \
            --project_folder hmp_coverage_checker \
            --samples hmp_ibd
```
**File created:**
<details>
   <summary>hmp_ibd_QUAST_top30.png</summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/20c08300-6173-4b50-b1d1-676784e91362" alt="image" width="1200" />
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

## All options:

- ```--running``` - whether to run in sample-centric or taxon-centric mode (options: ```taxon```/```sample```).
- ```---taxid``` - Which taxonomy ID's to plot. This can be a single taxonomy ID or a list separated by commas (e.g. ```980563,622,2949971``` or ```562```). This can be used in both running modes. 
- ```--samples``` - Which sample(s) to plot. This can be a single sample name or a list separated by commas (e.g. Sample1,Sample2,Sample3). This can be used in both running modes.
- ```--top_taxa``` - How many taxa to plot (only used for sample-centric mode).
- ```--sort_by``` - How to determine which are the top taxa (options: ```genome_fraction```/```kraken```/```QUAST```/```bowtie2``` corresponding to the columns ```QUAST genome fraction (%)```/```Kraken reads assigned```/```Proportion kraken reads mapped with QUAST```/```Proportion kraken reads mapped with Bowtie2```, respectively, in the coverage checker output). Note that if you choose QUAST/bowtie2 and ran coverage checker without a read limit then this may not be very helpful (only used for sample-centric mode). 
- ```--project_folder``` - The folder containing the coverage checker output. It is expected that this contains coverage_checker_output.tsv and the coverage folder at a minimum.
- ```--dpi``` - The dpi to save the figures with. Note that this may need to be reduced if plotting a large number of taxa or samples.
- ```--granularity``` - Used as the interval for plotting coverage. Default is 1000. Decreasing this will slow down plotting time but increase accuracy, and increasing it will speed it up and decrease accuracy.
