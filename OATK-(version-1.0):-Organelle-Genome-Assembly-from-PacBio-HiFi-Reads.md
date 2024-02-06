# OATK: Cornus florida 'Cherokee Brave'
I'm using Trinity's PacBio HiFi reads for the C. florida 'Cherokee Brave' genome assembly in order to mine out mitochondrial DNA and assemble a mitochondrial genome.
* Trinity's raw data: CherBrave_Run1_m64310e_211208_183918.fastq.gz, CherBrave_Run2_m54334Ue_211217_062947.fastq.gz, CherBrave_Run3_m54334Ue_220211_075016.fastq.gz
* 28X coverage (More info about the coverage of not only CherBrave, but AppSpring & Kousa K2 can be found [here](https://docs.google.com/spreadsheets/d/1vtvvffTnuX6rV5seVzqqFHjcfsohJT1HKr2yktmrNtM/edit#gid=994793508))
* OATK GitHub documentation can be found [here](https://github.com/c-zhou/oatk#)
* I ran everything on ISAAC NG cluster
* Path to working directory: `/lustre/isaac/proj/UTK0032/sniece`
* `run_oatk.qsh`

### Run OATK
```
#!/bin/bash
#SBATCH --job-name=oatk
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=150G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=2:30:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "Starting Step 1-HiFi Read Assembly" \
&& \
/lustre/isaac/proj/UTK0032/sniece/oatk/syncasm \
        -k 1001 \
        -c 720 \
        -t 10 \
        -o cf_cher_brave_c720 \
        CherBrave_Run1_m64310e_211208_183918.fastq.gz \
        CherBrave_Run2_m54334Ue_211217_062947.fastq.gz \
        CherBrave_Run3_m54334Ue_220211_075016.fastq.gz \
&& \
echo "Starting Step 2-HMM Annotation" \
&& \
/lustre/isaac/proj/UTK0032/sniece/oatk/hmm_annotation \
        -t 10 \
        --nhmmscan /lustre/isaac/proj/UTK0032/sniece/oatk/hmmer-3.4/src/nhmmscan \
        -o cf_cher_brave_c720.annot_mito.txt \
        /lustre/isaac/proj/UTK0032/sniece/oatk/OatkDB/v20230921/embryophyta_mito.fam \
        cf_cher_brave_c720.utg.final.gfa \
&& \
echo "Starting Step 3-Mitochondrial Genome Extraction" \
&& \
/lustre/isaac/proj/UTK0032/sniece/oatk/pathfinder \
        -m cf_cher_brave_c720.annot_mito.txt \
        -o cf_cher_brave_c720 \
        cf_cher_brave_c720.utg.final.gfa
```

* The c flag represents the ..., so in Trinity's raw data, it says that PAcBio coverage after the third run was 72 for haploid and 36 for diploid in addition to the 28x coverage. can do 5 to 10 times the coverage, so I tried: 140, 280, 360, and 720. Results in directories named `run1`. `run2`, `run_c140`,  `run_c280`, `run_c360`, `run_c720`


### Results
I realized after running that I was supposed to specify a plastid flag during step 3 of OATK. The way it works is that OATK pulls out organelles so I think I need to run one run with mitochondria and one with plastids to see what I need to filter out. So I need to re-run the script and specify the plastid sequences so that I can have the chloroplasts annotated.

### Re-Run OATK for plastids to see if it helps with filtering:
```
nano run_oatk_plastid.qsh
#!/bin/bash
#SBATCH --job-name=oatk
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=150G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=2:30:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "Starting Step 1-HiFi Read Assembly" \
&& \
/lustre/isaac/proj/UTK0032/sniece/oatk/syncasm \
        -k 1001 \
        -c 140 \
        -t 10 \
        -o cf_cher_brave_c140 \
        CherBrave_Run1_m64310e_211208_183918.fastq.gz \
        CherBrave_Run2_m54334Ue_211217_062947.fastq.gz \
        CherBrave_Run3_m54334Ue_220211_075016.fastq.gz \
&& \
echo "Starting Step 2-HMM Annotation" \
&& \
/lustre/isaac/proj/UTK0032/sniece/oatk/hmm_annotation \
        -t 10 \
        --nhmmscan /lustre/isaac/proj/UTK0032/sniece/oatk/hmmer-3.4/src/nhmmscan \
        -o cf_cher_brave_c140.annot_pltd.txt\
        /lustre/isaac/proj/UTK0032/sniece/oatk/OatkDB/v20230921/embryophyta_pltd.fam \
        cf_cher_brave_c140.utg.final.gfa \
&& \
echo "Starting Step 3-Plastid Genome Extraction" \
&& \
/lustre/isaac/proj/UTK0032/sniece/oatk/pathfinder \
        -p cf_cher_brave_c140.annot_pltd.txt \
        -o cf_cher_brave_c140 \
        cf_cher_brave_c140.utg.final.gfa
```

```
sbatch run_oatk_plastid.qsh
```


You can count the number of unique annotated mt gene in your assembly by running:
```
awk '!/^#/ {print $1}' cf_cher_brave.annot_mito.txt | sort | uniq -c | wc -l
```

# OATK: Cornus florida 'Appalachian Sping'
I'm using Trinity's PacBio HiFi reads for the C. florida 'Appalachian Spring' genome assembly in order to mine out mitochondrial DNA and assemble a mitochondrial genome.


### Run OATK with syncmer coverage of 95
```
cd /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/AppSpring_mtgenome
```

```
nano run_oatk_c95.qsh
```

```
#!/bin/bash
#SBATCH --job-name=oatk_AppSpring
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=150G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=2:30:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "Starting Step 1-HiFi Read Assembly" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/syncasm \
        -k 1001 \
        -c 95 \
        -t 20 \
        -o cf_AppSpring_c95 \
        /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/raw_data/AppSpring_HiFi/*.fastq.gz \
&& \
echo "Starting Step 2-HMM Annotation" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmm_annotation \
        -t 20 \
        --nhmmscan /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmmer-3.4/src/nhmmscan \
        -o cf_AppSpring_c95.annot_mito.txt \
        /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/OatkDB/v20230921/embryophyta_mito.fam \
        cf_AppSpring_c95.utg.final.gfa \
&& \
echo "Starting Step 3-Mitochondrial Genome Extraction" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/pathfinder \
        -m cf_AppSpring_c95.annot_mito.txt \
        -o cf_AppSpring_c95 \
        cf_AppSpring_c95.utg.final.gfa
```
* -c 95 because the combined diploid coverage was 19.1 so 5 times that is ~95
* All output files were moved to the directory, `c95_output`


### Run OATK with syncmer coverage of 190

```
nano run_oatk_c190.qsh
```

```
#!/bin/bash
#SBATCH --job-name=oatk_AppSpring
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=150G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=2:30:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "Starting Step 1-HiFi Read Assembly" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/syncasm \
        -k 1001 \
        -c 190 \
        -t 20 \
        -o cf_AppSpring_c190 \
        /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/raw_data/AppSpring_HiFi/*.fastq.gz \
&& \
echo "Starting Step 2-HMM Annotation" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmm_annotation \
        -t 20 \
        --nhmmscan /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmmer-3.4/src/nhmmscan \
        -o cf_AppSpring_c190.annot_mito.txt \
        /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/OatkDB/v20230921/embryophyta_mito.fam \
        cf_AppSpring_c190.utg.final.gfa \
&& \
echo "Starting Step 3-Mitochondrial Genome Extraction" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/pathfinder \
        -m cf_AppSpring_c190.annot_mito.txt \
        -o cf_AppSpring_c190 \
        cf_AppSpring_c190.utg.final.gfa
```
* -c 190 because the combined diploid coverage was 19.1 so 10 times that is ~190
* All output files were moved to the directory, `c190_output`


# OATK: Cornus kousa K2
I'm using Trinity's PacBio HiFi reads for the C. kousa K2 genome assembly in order to mine out mitochondrial DNA and assemble a mitochondrial genome.


### Run OATK with syncmer coverage of 180
```
cd /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/KousaK2_mtgenome
```

```
nano run_oatk.qsh
```

```
#!/bin/bash
#SBATCH --job-name=oatk_KousaK2
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=500G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "Starting Step 1-HiFi Read Assembly" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/syncasm \
        -k 1001 \
        -c 180 \
        -t 20 \
        -o ck_KousaK2_c180 \
        /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/raw_data/KousaK2_HiFi/*.fastq.gz \
&& \
echo "Starting Step 2-HMM Annotation" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmm_annotation \
        -t 20 \
        --nhmmscan /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmmer-3.4/src/nhmmscan \
        -o ck_KousaK2_c180.annot_mito.txt \
        /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/OatkDB/v20230921/embryophyta_mito.fam \
        ck_KousaK2_c180.utg.final.gfa \
&& \
echo "Starting Step 3-Mitochondrial Genome Extraction" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/pathfinder \
        -m ck_KousaK2_c180.annot_mito.txt \
        -o ck_KousaK2_c180 \
        ck_KousaK2_c180.utg.final.gfa
```
* -c 180 because the combined diploid coverage was 36.3 times 5 was ~180.
* Memory was increased for this compared to Cherokee Brave and Appalachian Spring due to running out of memory when set to 150GB.


### Run OATK with syncmer coverage of 360
```
cd /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/KousaK2_mtgenome
```

```
nano run_oatk.qsh
```

```
#!/bin/bash
#SBATCH --job-name=oatk_KousaK2
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=500G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "Starting Step 1-HiFi Read Assembly" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/syncasm \
        -k 1001 \
        -c 360 \
        -t 20 \
        -o ck_KousaK2_c360 \
        /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/raw_data/KousaK2_HiFi/*.fastq.gz \
&& \
echo "Starting Step 2-HMM Annotation" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmm_annotation \
        -t 20 \
        --nhmmscan /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmmer-3.4/src/nhmmscan \
        -o ck_KousaK2_c360.annot_mito.txt \
        /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/OatkDB/v20230921/embryophyta_mito.fam \
        ck_KousaK2_c360.utg.final.gfa \
&& \
echo "Starting Step 3-Mitochondrial Genome Extraction" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/pathfinder \
        -m ck_KousaK2_c360.annot_mito.txt \
        -o ck_KousaK2_c360 \
        ck_KousaK2_c360.utg.final.gfa
```
* -c 360 because the combined diploid coverage was 36.3 times 10 was ~360.

# Convert final mt genome gfa to fasta
```
#convert gfa to fasta
awk '/^S{print ">"$2;print $3}' \
<filename>.gfa \
> <filename>.fasta
```


# Run minimap2 (version 2.17)
```
conda create -n minimap2 -c bioconda minimap2
```


```
nano run_minimap2_alignment.qsh
```

```
#!/bin/bash
#SBATCH --job-name=oatk_AppSpring
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=150G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=2:30:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu
eval "$(conda shell.bash hook)"
conda activate minimap2

mitochondrial_genome=/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/raw_data/Rhododendron_mt_genome_CM024966.fasta
AppSpring_in=/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/2_gfa2fasta/cf_AppSpring_c95.utg.final.fasta
AppSpring_mapped_mt_out=$(basename $AppSpring_in | sed 's/.fasta/.mt_alignments.paf/')

# Mitochondrial alignments
minimap2 \
        -t 20 \
        -x asm5 \
        $AppSpring_in \
        $mitochondrial_genome \
        > $AppSpring_mapped_mt_out
```