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

## 2. Run GetOrganelle
```

```