# What does tax2acc?

The application `tax2acc.py` will download files to build a database that maps taxonomic identifiers to accessions. 
As shown in the [taxonomy schema](https://github.com/mariehoffmann/tax2acc/wiki/Database-Schema), the taxonomy database has four relations. Three of them are a subset of the tables provided by NCBI when downloading the taxonomy package, whereas *Accessions* contains a pre-computed list of available accessions given a taxonomic identifier (taxID). For details see [Wiki Taxonomy](https://github.com/mariehoffmann/tax2acc/wiki/Database-Schema).

  
From hereon I assume, you use PostgreSQL, the taxonomy files and the *nt* dataset provided by NCBI, but you can use any reference sequence file following the same format, i.e. fasta format and NCBI nomenclatura for accession numbers. In case you use the `setup.sh` script, the following directories will be created:

  * `~/tax2acc/tmp` for temporary files
  * `~/tax2acc/taxDB` for the taxonomy database
  * `~/tax2acc/blastDB` for the reference database   

## Prerequisites

  * Python 3.2 to 3.7 or Python Anaconda
  * [psycopg2](http://initd.org/psycopg/docs/install.html#prerequisites) - a PostgreSQL adapter for Python
    * install with `pip` when using Python and `conda` when using the Anaconda distribution
  * PostgreSQL 7.4 to 11
  * Free space depending on the size of your reference data set. The complete `nt(.fasta)` data set is about 210 GB large.
  * Make sure that you have write permissions for the download and build locations.

## Step 1: Clone tax2acc
In your git directory:
```
cd ~/git
git clone https://github.com/mariehoffmann/tax2acc.git
cd tax2acc
```

## Step 2: Download Taxonomy Database
Skip this step if you have already locally stored the files necessary to build taxonomy scheme, i.e. `nodes.dmp`, `taxidlineage.dmp`, and `names.dmp` or can directly access them, otherwise they will be downloaded and extracted from `ftp://ftp.ncbi.nih.gov/pub/taxonomy/new_taxdump/new_taxdump.tar.gz`.

To start the download call 
```
python tax2acc.py --taxonomy
```

## Step 3: Download Reference File
Per default the `nt` (non-human nucleotide) data set will be downloaded and parsed to collect existing accession numbers. In case you want to use a different reference source file, create a copy of `config.py`, say `my_config.py`, and hand it over via the `--config` (short: `-c`) flag. You can use any reference sequence file satisfying the NCBI nomenclatura for accession numbers.
To start the download call 
```
python tax2acc.py (--reference|-r) [--config|-c <config_file>]
```

## Step 4: Build Database
Start first the installed PostgreSQL server. The script will now create the schema, extract data relevant to reflect the taxonomic tree structure, and perform for each accession an `http` query in order to get the taxID assigned to it. Data is inserted row-wise into the tables (instead of bulk) to ensure constraint satisfaction.

```
python tax2acc.py (--build|-b) [--config|-c <config_file>]
```