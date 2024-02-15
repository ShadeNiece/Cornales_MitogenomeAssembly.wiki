# Run GetOrganelle
Reference [GetOrganelle's GitHub](https://github.com/Kinggerm/GetOrganelle) for more information.

## 1. Install GetOrganelle v1.7.7.0
```
cd /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/getorganelle
conda create -n getorganelle -c bioconda getorganelle
conda activate getorganelle
```

You then need to download and initialize the database of your preferred organelle genome type. I'll be doing the plant plastid and mitochondrial databases.
```
get_organelle_config.py --add embplant_pt,embplant_mt
```
The database will be located at `~/.GetOrganelle` by default

## 2. Run GetOrganelle starting with OATK assembly
GetOrganelle has a function that allows you to use assemblies that were made from long read assemblers (such as OATK in my case) as that input to run the `get_organelle_from_assembly.py` script.

### 1. Symbolically link the CherBrave and AppSpring OATK final mitochondrial assemblies (these are the unclean versions-I want to see how the unclean assemblies do with GetOrganelle first)
```
ln -s /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/oatk_runs/run_c140/cf_cher_brave.utg.final.gfa
ln -s /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/AppSpring_mtgenome/c95_output/cf_AppSpring_c95.utg.final.gfa
```

### 2. Make script to run GetOrganelle on CherBrave
```
nano run_getorganelle.qsh
```

```
#!/bin/bash
#SBATCH --job-name=getorganelle_CherBrave
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

get_organelle_from_assembly.py \
        -F embplant_mt \
        -g cf_cher_brave.utg.final.gfa \
        -o getorganelle_CherBrave_output \
        -t 30
```
* `-g` input graph must be FASTG or GFA formatted assembly graph file (I'm using my uncleaned OATK assembly for CherBrave & AppSpring)
* `-F` organelle_type i.e. embplant_pt or embplant_mt
* `-o` output directory
* `-t` maximum threads to use
* `--verbose` enable verbose running log_handler

### 3. Make script to run GetOrganelle on AppSpring
```
nano run_getorganelle.qsh
```

```
#!/bin/bash
#SBATCH --job-name=getorganelle_AppSpring
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

get_organelle_from_assembly.py \
        -F embplant_mt \
        -g cf_AppSpring_c95.utg.final.gfa \
        -o getorganelle_AppSpring_output \
        -t 30
```

## 3. Copy to desktop to view in bandage
In personal terminal:
```
scp -r 'lwy647@login.isaac.utk.edu:/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/getorganelle/*_output' .
```

## 4. Run GetOrganelle starting with Cornales genome skimming WGS reads
### 1. Download SRA Toolkit
```
cd /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/getorganelle/1_sra_retrieval
conda create -n sra-tools -c bioconda sra-tools
conda activate sra-tools
```

### 2. Prefetch & faster dump
```
prefetch ERR5555092
```
