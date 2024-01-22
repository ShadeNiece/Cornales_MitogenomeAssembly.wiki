### Install MITObim
Reference the [MITObim GitHub](https://github.com/chrishah/MITObim) for more info.

**1. Install MIRA 4 (version 4.0.2).**
```
cd /lustre/isaac/proj/UTK0032/sniece/mitobim
wget https://sourceforge.net/projects/mira-assembler/files/MIRA/stable/mira-4.0.2.tar.bz2

```
* More info about installing/troubleshooting for MIRA can be found on the [GitHub](https://github.com/bachev/mira)

**2. Install MITObin (version 1.9.1) wrapper and download the test data to make sure it runs properly before running your actual data.**
```
git clone --recursive https://github.com/chrishah/MITObim.git
tar -xvzf testdata1.tgz #unzip testdata1 file
chmod a+x MITObim.pl #makes MITObim.pl executable
export LC_ALL=C #I don't know why I had to do this, but you can set locale explicitly before running the "mira" software. Set the LC_ALL environment variable to a specific locale.
```

**3. Test wrapper script to make sure it's installed properly.**
```
/lustre/isaac/proj/UTK0032/sniece/mitobim/MITObim/MITObim.pl
```
* This should give a list of flags you can use


### Running [Tutorial I](https://github.com/chrishah/MITObim) to test functionality.
**1. Create and move into directory called `tutorial1`**
```
mkdir tutorial1
cd tutorial1
```

**2. Link reads file and reference mt genome.**

I have MIRA 4 installed, so I followed the mapping assembly step for MIRA versions 4 and newer.
```
ln -s /lustre/isaac/proj/UTK0032/sniece/mitobim/MITObim/testdata1/Tthymallus-150bp-300sd50-interleaved.fastq reads.fastq
ln -s /lustre/isaac/proj/UTK0032/sniece/mitobim/MITObim/testdata1/Salpinus-mt-genome-NC_000861.fasta reference.fa
```
* reads.fastq is the actual WGS data from which we are trying to extract mt sequences from
* reference.fa MUST end in `.fa` because MIRA 4 requires a quality file if ending in `.fasta`

**3. Create a manifest file named `manifest.conf` specifying the parameters for your MIRA assembly.**
```
#Run this directly in-line, so it creates the conf file. You can nano into it after to check that it was made.
echo -e "\n#manifest file for basic mapping assembly with illumina data using MIRA 4\n\nproject = initial-mapping-testpool-to-Salpinus-mt\n\njob=genome,mapping,accurate\n\nparameters = -NW:mrnl=0 -AS:nop=1 SOLEXA_SETTINGS -CO:msr=no\n\nreadgroup\nis_reference\ndata = reference.fa\nstrain = Salpinus-mt-genome\n\nreadgroup = reads\ndata = reads.fastq\ntechnology = solexa\nstrain = testpool\n" > manifest.conf
nano manifest.conf
```

If you open the newly made configuration file, it should look like:
```
#manifest file for basic mapping assembly with illumina data using MIRA 4

project = initial-mapping-testpool-to-Salpinus-mt

job=genome,mapping,accurate

parameters = -NW:mrnl=0 -AS:nop=1 SOLEXA_SETTINGS -CO:msr=no

readgroup
is_reference
data = reference.fa
strain = Salpinus-mt-genome

readgroup = reads
data = reads.fastq
technology = solexa
strain = testpool
```

4. Run MIRA 4.
```
nano run_mira.qsh
#!/bin/bash
#SBATCH --job-name=mira_assembly
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=2:30:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

export PATH=$PATH:/lustre/isaac/proj/UTK0032/sniece/mitobim/mira_4.0.2_linux-gnu_x86_64_static/bin/mirabait
export PATH=$PATH:/lustre/isaac/proj/UTK0032/sniece/mitobim/mira_4.0.2_linux-gnu_x86_64_static/bin/miraconvert
export PATH=$PATH:/lustre/isaac/proj/UTK0032/sniece/mitobim/mira_4.0.2_linux-gnu_x86_64_static/bin/miramem
export PATH=$PATH:/lustre/isaac/proj/UTK0032/sniece/mitobim/mira_4.0.2_linux-gnu_x86_64_static/bin/mira
export LC_ALL=C

/lustre/isaac/proj/UTK0032/sniece/mitobim/mira_4.0.2_linux-gnu_x86_64_static/bin/mira \
        manifest.conf
```
* I was having issues with my paths and finding executables, so I just put them all in the script.
* this creates a directory named `initial-mapping-testpool-to-Salpinus-mt_d_results` and in it, there are four other directories:
```
[lwy647@login2 initial-mapping-testpool-to-Salpinus-mt_assembly]$ ls
initial-mapping-testpool-to-Salpinus-mt_d_chkpt
initial-mapping-testpool-to-Salpinus-mt_d_results
initial-mapping-testpool-to-Salpinus-mt_d_info
initial-mapping-testpool-to-Salpinus-mt_d_tmp
```
* The newly constructed reference is contained in `initial-mapping-testpool-to-Salpinus-mt_out.maf` in the `initial-mapping-testpool-to-Salpinus-mt_d_results` directory.


**5. Baiting and iterative mapping using the MITObim.pl script.**
Go back into main `tutorial` directory and create script to run mitobim.

```
cd ../../
nano run_mitobim.qsh
```

```
#!/bin/bash
#SBATCH --job-name=mitobim
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=2:30:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

/lustre/isaac/proj/UTK0032/sniece/mitobim/MITObim/MITObim.pl \
-start 1 \
-end 10 \
-sample testpool \
-ref Salpinus_mt_genome \
-readpool reads.fastq \
-maf /lustre/isaac/proj/UTK0032/sniece/mitobim/tutorial1/initial-mapping-testpool-to-Salpinus-mt_assembly/initial-mapping-testpool-to-Salpinus-mt_d_results/initial-mapping-testpool-to-Salpinus-mt_out.maf
```
* In the original script, you can put `&> <log file name>` to basically have a log og mitobin's run, but since I ran on slurm, I removed this option since it will be contained in the slurm file anyways.
* An interaction file will be made for each iteration ran for mitobim. This example had 5, so the final mt genome assembly is contained in the `iteration5` directory.

The final, complete mt genome assembly can be found here:
```
cd iteration5/testpool-Salpinus_mt_genome_assembly/testpool-Salpinus_mt_genome_d_results/testpool-Salpinus_mt_genome_out_testpool.unpadded.fasta
```

* IMPORTANT NOTE: The documentation says you can use PacBio reads but when I dove deeper into the MIRA documentation, it basically said that MIRA isn't optimized for PacBio reads but you could still try at your own discretion. I tried running and it failed due to reads being too long. I've stopped here for this for now at least...