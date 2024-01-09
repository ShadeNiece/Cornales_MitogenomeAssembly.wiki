# OATK (version 1.0): Organelle Genome Assembly from HiFi Reads
I'm using Trinity's PacBio HiFi reads for the Cornus Florida 'Cherokee Brave' genome assembly in order to mine out mitochondrial DNA and assemble a mitochondrial genome.
* Trinity's raw data: CherBrave_Run1_m64310e_211208_183918.fastq.gz, CherBrave_Run2_m54334Ue_211217_062947.fastq.gz, CherBrave_Run3_m54334Ue_220211_075016.fastq.gz
* 28X coverage
* OATK GitHub documentation can be found [here](https://github.com/c-zhou/oatk#)
* I ran everything on ISAAC NG cluster
* Path to working directory: `/lustre/isaac/proj/UTK0032/sniece`
* `run_oatk.qsh`


```
#!/bin/bash
#SBATCH --job-name=oatk
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

/lustre/isaac/proj/UTK0032/sniece/oatk/oatk \
        -k 1001 \ #specifies the syncmer size (default)
        -c 140 \ #specifies syncmer coverage threshold(5*28x coverage)
        -t 20 \ #threads
        --nhmmscan /lustre/isaac/proj/UTK0032/sniece/oatk/hmm_annotation \ #path to nhmmscan exe$
        -m /lustre/isaac/proj/UTK0032/sniece/oatk/OatkDB/v20230210/angiosperm_mito.fam \ #specifies mt gene profile database, where program parses mt g$
        -o cf_cher_brave \ #output file name
        CherBrave_Run1_m64310e_211208_183918.fastq.gz CherBrave_Run2_m54334Ue_211217_062947.fast$
```        


