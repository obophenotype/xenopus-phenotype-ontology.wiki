**This is a stub, documentation follows soon**

The pre-processing pipeline is run as follows
* Go to the src/patterns directory
* `./run.sh make reserved_iris.txt` to generate a file containing all currently used IRIs
* `./run.sh make auto_patterns -B` (does not currently work as ODK needs to get pandas installed)
* `./run.sh make pattern_iris -B`: Fill in missing iris in manual tsv files