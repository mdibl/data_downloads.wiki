# Biocore Data Downloads Repos

A repository to create automations that download external bioinformatics Datasets.

For each Bioinformatics database source, this package can be setup to run an automation that checks if a new version of the database is available. As soon as it detects a new release , the automation will download it locally.

## What It Does

For each database source,the automation creates a root directory that is the name of the database in the path set in the main Configuration (EXTERNAL_DATA_BASE). The organization of files under these root directories
will depend on the way a given data source publishes its data.

### Release-Centric Data Sources
 Under data source root directory, you will find:
  * A file (current_release_NUMBER) that stores the latest release of the data source
  * A directory for each version downloaded
  * A symbolic "current"  that points to the latest version

### Non Release-Centric Data Sources
 Under data source root directory, the files will be stored by datasets
 or as specified in variables DATASETS, or/and TAXA in the data source configuration file 

## Getting Started
* [[How To Install This Package| How-To-Install-This-Package]]
* [[How To Run Dataset Download | How-To-Run-Dataset-Download]]
* [[Bioinformatics Databases Included | Bioinformatics-Databases-Included]]

## Dependencies
### System

This was tested on Linux and Mac OS environments

### Software 
Globally Installed dependencies 
* wget
* tar
* unzip
* gunzip

```
To verify that these software are installed, run the following commands:
To check wget install, run:   which wget
To check tar install, run:    which tar
To check unzip install, run:  which unzip
To check gunzip install, run: which gunzip

```