Note that this is just the steps that I have used to be able to run GeCoCheck for now. I will come back to this to extend it and add further instructions at some point!

Get all genomes:
```{bash, eval=FALSE}
wget https://data.gtdb.ecogenomic.org/releases/release226/226.0/genomic_files_reps/gtdb_genomes_reps_r226.tar.gz
tar -xvf gtdb_genomes_reps_r226.tar.gz
mkdir gtdb_genomes
find gtdb_genomes_reps_r226/ -type f -print0 | xargs -0 mv -t gtdb_genomes/
ls gtdb_genomes | wc -l
#143615
wget https://data.gtdb.ecogenomic.org/releases/release226/226.0/ar53_metadata_r226.tsv.gz
wget https://data.gtdb.ecogenomic.org/releases/release226/226.0/bac120_metadata_r226.tsv.gz
gunzip *
```

Rename all genomes with taxonomy ID and make assembly summary that is compatible:
```{python, eval=FALSE}
import pandas as pd
import os
import zipfile
import pickle

bac = pd.read_csv('bac120_metadata_r226.tsv', index_col=0, header=0, sep='\t')
arc = pd.read_csv('ar53_metadata_r226.tsv', index_col=0, header=0, sep='\t')
genomes = os.listdir('gtdb_genomes/')
k2_tax = '/bigpool/shared/kraken_databases/k2_gtdb_genome_reps_20250609/seqid2taxid.map'

seq2taxid = {}
for row in open(k2_tax, 'r'):
  row = row.replace('\n', '').split('\t')
  seq2taxid[row[0].split('|')[-1]] = row[1]

genome_tax = {}
no_taxid = []
count = 0
for genome in genomes:
  if genome in genome_tax: continue
  try:
    with gzip.open('gtdb_genomes/'+genome, 'rt', encoding='utf-8') as f:
      file_content = f.read()
      first_row = file_content.split('\n')[0]
      seq_name = first_row.replace('>', '').split(' ')[0]
      try:
        taxid = seq2taxid[seq_name]
        genome_tax[genome] = taxid
      except:
        no_taxid.append(genome)
  except:
    no_taxid.append(genome)
  if count % 1000 == 0: print(count)
  count += 1
  
with open('genome_tax.dict', 'wb') as f:
    pickle.dump(genome_tax, f)
  
count = 0
for genome in genome_tax:
  if count > 10: break
  print(genome, genome_tax[genome])
  count += 1
  
rename = {}
for row in bac.index.values:
  rename[row] = row.split('_', 1)[1]

for row in arc.index.values:
  rename[row] = row.split('_', 1)[1]
  
bac = bac.rename(index=rename)
arc = arc.rename(index=rename)

assemblies_bac = []
assemblies_arc = []
move_genomes = []

for genome in genome_tax:
  genome_name = genome.replace('_genomic.fna.gz', '')
  archaea = None
  if genome_name in arc.index.values:
    tax = arc.loc[genome_name, 'gtdb_taxonomy']
    archaea = True
  else:
    tax = bac.loc[genome_name, 'gtdb_taxonomy']
    archaea = False
  species = tax.split('s__')[-1].replace(' ', '_')
  if archaea == False:
    assemblies_bac.append([genome, genome_name, tax, species, genome_tax[genome], 'gtdb_genomes/'+genome_tax[genome]+'_'+species+'.fna.gz'])
  else:
    assemblies_arc.append([genome, genome_name, tax, species, genome_tax[genome], 'gtdb_genomes/'+genome_tax[genome]+'_'+species+'.fna.gz'])
  move_genomes.append('mv gtdb_genomes/'+genome+' gtdb_genomes/'+genome_tax[genome]+'_'+species+'.fna.gz')

with open('genomes_to_move.txt', 'w') as f:
  for cmd in move_genomes:
    q = f.write(cmd+'\n')
    
assemblies_arc = pd.DataFrame(assemblies_arc, columns=['Original genome filename', 'NCBI genome name', 'gtdb_taxonomy', 'gtdb_species', 'species_taxid', 'ftp_path']).set_index('NCBI genome name')
assemblies_arc['refseq_category'] = 'reference genome'

assemblies_bac = pd.DataFrame(assemblies_bac, columns=['Original genome filename', 'NCBI genome name', 'gtdb_taxonomy', 'gtdb_species', 'species_taxid', 'ftp_path']).set_index('NCBI genome name')
assemblies_bac['refseq_category'] = 'reference genome'
    
with open('assembly_summary_archaea.txt', 'w') as f:
  q = f.write('## assembly summary put together from GTDB genomes\n')

assemblies_arc.to_csv('assembly_summary_archaea.txt', mode='a', sep='\t')

with open('assembly_summary_bacteria.txt', 'w') as f:
  q = f.write('## assembly summary put together from GTDB genomes\n')

assemblies_bac.to_csv('assembly_summary_bacteria.txt', mode='a', sep='\t')

```

Move genomes:
```{bash, eval=FALSE}
parallel -j 10 :::: genomes_to_move.txt
```

Unzip genomes:
```{python, eval=FALSE}
import os

genomes = os.listdir('gtdb_genomes')
with open('unzip_genomes.txt', 'w') as f:
  for gen in genomes:
    q = f.write('gunzip gtdb_genomes/'+gen+'\n')
```

```{bash, eval=FALSE}
parallel -j 10 :::: unzip_genomes.txt
mkdir bowtie2_db
```

```{bash, eval=FALSE}
mkdir GeCoCheck_out
cp /bigpool/shared/GeCoCheck/gtdb_genomes/assembly_summary_* GeCoCheck_out/

coverage_pipeline.py \
            --processors 24 \
            --sample_metadata metadata.csv \
            --project_name MoteshareieMTS_RunNS197 \
            --fastq_dir cat_reads \
            --kraken_kreport_dir kraken2_kreport_gtdb \
            --kraken_outraw_dir kraken2_outraw_gtdb \
            --output_dir GeCoCheck_out \
            --genome_dir /bigpool/shared/GeCoCheck/gtdb_genomes/gtdb_genomes \
            --bowtie2_db_dir /bigpool/shared/GeCoCheck/gtdb_genomes/bowtie2_db \
            --coverage_program Bowtie2 \
            --read_lim 100

filter_kraken_outraw.py \
            --kraken_outraw_dir kraken2_outraw_gtdb/ \
            --gecocheck_out_dir GeCoCheck_out/ \
            --kraken_kreport_dir kraken2_kreport_gtdb/ \
            --read_limit 10 \
            --sample_metadata metadata.csv \
            --project_name MoteshareieMTS_RunNS197 \
            --unchecked classified \
            --for_stratified_out \
            --kraken_database /bigpool/shared/kraken_databases/k2_gtdb_genome_reps_20250609/
            
mkdir GeCoCheck_out/kraken2_outraw_unverified
mv GeCoCheck_out/kraken2_outraw_checked/*unverified.kraken GeCoCheck_out/kraken2_outraw_unverified/

```