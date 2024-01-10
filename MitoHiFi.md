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
singularity exec mitohifi.sif findMitoReference.py --species "Cornus florida" --outfolder /lustre/isaac/proj/UTK0032/sniece/MitoHiFi --min_length 14000

```