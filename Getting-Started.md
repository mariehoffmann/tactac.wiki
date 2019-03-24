# Getting Started
In order to run the *in silico* PCR tool on the latest reference dataset provided by e.g. NCBI on their [downlad page](ftp://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/), you have to setup two databases: one that allows efficient parsing in the taxonomic tree, and one that allows search for sequence matches via BLAST. From hereon I assume, you use PostgreSQL, the taxonomy files and the *nt* dataset provided by NCBI, but you can use any reference sequence file following the same format, i.e. fasta format and NCBI nomenclatura for accession numbers. In case you use the `setup.sh` script, the following directories will be created:

  * `~/tax2acc/tmp` for temporary files
  * `~/tax2acc/taxDB` for the taxonomy database
  * `~/tax2acc/blastDB` for the reference database   

## Prerequisites

  * Python 3.2 to 3.7 or Python Anaconda
  * [psycopg2](http://initd.org/psycopg/docs/install.html#prerequisites) - a PostgreSQL adapter for Python
    * install with `pip` when using Python and `conda` when using the Anaconda distribution
  * PostgreSQL 7.4 to 11
  * Free space depending on the size of your reference data set. The complete `nt(.fasta)` data set is about 210 GB large.

## Step 1: Clone tax2acc
In your git directory:
```
cd ~/git
git clone https://github.com/mariehoffmann/tax2acc.git
cd tax2acc
```

## Step 2: Build Taxonomy Database
Launch the `setup` routine which will
  * create a directory for the taxonomy database (`~/isPCR/taxDB`)
  * downloads the latest taxonomy with md5 hash check
  * builds the taxonomy database

The same procedure applies to updates of the taxonomy.

```
python setup.py --taxonomy
```
If you wish to separate download and building you can do
```
python setup.py --taxonomy --download
python setup.py --taxonomy --build
```  
As shown in the [taxonomy schema](https://github.com/mariehoffmann/isPCR/wiki/Taxonomy-Database), the taxonomy database has four relations. Three of them are a subset of the tables provided by NCBI when downloading the taxonomy package, whereas *Accessions* contains a pre-computed list of available accessions given a taxonomic identifier (taxid). For details see [Wiki Taxonomy](https://github.com/mariehoffmann/isPCR/wiki/Taxonomy-Database).

Make sure that you have write permissions for the download and build locations.