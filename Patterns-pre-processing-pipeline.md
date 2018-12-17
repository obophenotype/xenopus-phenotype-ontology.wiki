**This is a stub, documentation follows soon**

The pre-processing pipeline is run as follows
* Merge any pull requests on GitHub you think should be merged
* Make sure you pull all changes to your local xpo repo (git pull)
* Open terminal
* Run: `docker pull obolibrary/odkfull` 
  * This updates the current ODK you have installed to the latest version.
* In terminal go to the patterns directory: `cd xpo/src/patterns/`
* Run: `sh run.sh sh xpo_pipeline.sh` (sh run.sh wraps the call into the ODK)
  * This runs the automated pipeline that
    * Downloads xao, and adds abnormal and abnormalMorphology phenotypes for all XAO classes except the ones you blacklisted.
    * For all tsv files, add ZP ids where missing.
    * Fill in missing iris in all TSV files were you left the defined_classes blank
* Go to ontology directory: `cd ../ontology/` 
* Run: `sh run.sh make prepare_release`
  * When this is done, create a new branch, and commit all changed files to the new branch
  * Publish branch on Github and create pull request