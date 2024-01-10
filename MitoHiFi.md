## Installation
MitoHiFi's documentation can be found on their [GitHub](https://github.com/marcelauliano/MitoHiFi). There are three ways you can install, but I found that installing with singularity was the easiest one.
```
singularity build mitohifi.sif docker://ghcr.io/marcelauliano/mitohifi:master
singularity exec mitohifi.sif mitohifi.py
```
This above code will install mitohifi and will give list of usage to verify installation

## Run MitoHiFi
if in any other directory other than where mitohifi is installed, you have to specify the path to mitohifi
```
mdir Reference
#!/bin/bash
#SBATCH --job-name=mitohifi_reference
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=2:30:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

singularity exec mitohifi.sif \
        findMitoReference.py \
                --species "Cornus florida" \
                --outfolder /lustre/isaac/proj/UTK0032/sniece/MitoHiFi/Reference \
                --min_length 500000
```