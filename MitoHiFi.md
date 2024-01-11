## Installation
MitoHiFi's documentation can be found on their [GitHub](https://github.com/marcelauliano/MitoHiFi). There are three ways you can install, but I found that installing with singularity was the easiest one.
```
singularity build mitohifi.sif docker://ghcr.io/marcelauliano/mitohifi:master
singularity exec mitohifi.sif mitohifi.py
```
This above code will install mitohifi and will give list of usage to verify installation

## Run MitoHiFi
* If in any other directory other than where mitohifi is installed, you have to specify the path to mitohifi
### Get reference mitochondrial genome to use for running MitoHiFi
```
mdir Reference
cd Reference
```

```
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
* This generated several files. The two most important ones mitohifi needs to run are: OR882848.1.fasta and OR882848.1.gb
* MitoHiFi requires a complete and annotated mitochondrial genome. The closest-related complete, annotated mt genome to Cornus Florida is for Hancornia speciosa. More info about this genome can be found [here](https://www.ncbi.nlm.nih.gov/nuccore/OR882848.1/).
* I looked at the mitochondrial genomes in Lamiids and Ericales (both asteroids like Cornales) and their mt genomes ranged ~600Kb-800Kb, so I chose a lower minimum threshold of 500Kb since nobody knows how large mitochondrial genomes are for Cornales, specifically Cornus florida. This corresponds to the --min_length flag.
### Run MitoHiFi
I found that MitoHiFi only takes one fasta input, so I concatenated the 3 HiFi runs before running mitohifi.
```
#go back to directory that holds three fasta files
cd /lustre/isaac/proj/UTK0032/sniece
nano combine_fasta.qsh
#!/bin/bash
#SBATCH --job-name=combine_raw_fasta
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=2:30:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

cat CherBrave_Run1_m64310e_211208_183918.fastq.gz CherBrave_Run2_m54334Ue_211217_062947.fastq.gz CherBrave_Run3_m54334Ue_220211_075016.fastq.gz > CherBrave_combined.fastq.gz
```

Now run mitohifi:
```
nano run_mitihifi.qsh
```
```
#!/bin/bash
#SBATCH --job-name=mitohifi
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

singularity exec mitohifi.sif \
        mitohifi.py \
                -r /lustre/isaac/proj/UTK0032/sniece/CherBrave_combined.fastq.gz \
                -f /lustre/isaac/proj/UTK0032/sniece/MitoHiFi/Reference/OR882848.1.fasta \
                -g /lustre/isaac/proj/UTK0032/sniece/MitoHiFi/Reference/OR882848.1.gb \
                -t 20 \
                -o 1 \
                -a plant
```

I gave this job 24 hours to run due to the large size of the input fasta file. I tried running in 2 hours previously and it timed out. In total, it took just over 6 hours to complete.
* -o Organism genetic code following NCBI table (for
                        mitogenome annotation)
* -a specifies organism type. Can choose animal, plant, fungi

### MitoHiFi Results
Heads up: plant mitochondria have complex mitogenome that contain lots of repeat regions, which can be long. MitoHiFi doesn't handle this well (yet), but I still wanted to see what I got. There were a total of 70 mito contigs after mitohifi completed, including the final mitogenome. This results are completely expected for plants and mitohifi. The developer of mitohifi recommended manual curation after that-could probably blast the Contig sequences to see if mitochondrial results come back-if not, probably safe to say they could be tossed.

Important files: 
* contigs_stats.tsv
* final_mitogenome.fasta
* final_mitogenome.gb
* final_mitogenome.coverage.png
* final_mitogenome.annotation.png
* coverage_plot.png
* contigs_annotations.png


