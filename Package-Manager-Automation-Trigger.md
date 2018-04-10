A wrapper script to call getSourceVersion.sh/setSourceVersion.sh and download.sh scripts
to download the current version of the Data source.

If a second argument is specified, then it's used as the version to download.

### Usage : ./trigger_download.sh <source_name> <source_version>
1. cd to the repos root directory
2. run ./trigger_download.sh <source_name><source_version>

### What it does:
 1) sources global configs
 2) Calls the appropriate getDataSourceVersion.sh/setDataSourceVersion.sh to update the release flag file
 3) Check if the specified tool version is installed
 4) Trigger the download if the specified source's version is not installed
 5) If needed, creates symbolic "current" to point to the latest version
