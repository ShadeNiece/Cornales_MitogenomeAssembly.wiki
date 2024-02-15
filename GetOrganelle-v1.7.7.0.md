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
```

```
* `-g` input graph must be FASTG or GFA formatted assembly graph file
* `-F` organelle_type i.e. embplant_pt or embplant_mt
* `-o` output directory
* `-t` maximum threads to use
* `--verbose` enable verbose running log_handler