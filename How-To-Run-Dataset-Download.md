## Running trigger_download.sh
Make sure you've ran the setup script and updated the "Configuration" with the correct path.

The script  can be ran either by proving the full path to the script, or
from the repos's root directory.
In this tutorial we assume we are running all the scripts from the repos root.

**trigger_download.sh** is a wrapper script that calls getSourceVersion.sh/setSourceVersion.sh and download.sh scripts 
to download the current version of the Data source.
If a second argument is specified, then it's used as the version to download.

**USAGE:** ./trigger_download.sh source_name [release_version]
```
Example 1: ./trigger_download.sh ensembl

The above command tells the trigger script to download Ensembl's latest release

Example 2: ./trigger_download.sh ensembl 91

The above command tells the trigger script to download Ensembl release 91
```

**Note:**
``` The second argument will be used only for release-centric sources ```