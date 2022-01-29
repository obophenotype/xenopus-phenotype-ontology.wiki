**This is a stub. Documentation is currently in development.**

Create new XPO terms.
* To add new classes to a currently used pattern, open the relevant TSV file in `/path/to/xenopus-phenotype-ontology/src/patterns/data/manual`.
* On a new line under the existing entries, enter the ontology ID and label in the appropriate columns for each variable (there will be one or more).
  * For example, to create a class for _absent tail_:
    * Open the abnormalAbsenceOfAnatomicalEntity.tsv file and enter 'XAO:0003026' and 'tail' in the 'anatomical_entity' and 'anatomical_entity_label' columns, respectively.
    * Leave the 'defined_class' column blank, as a new IRI will be generated and filled in here by the processing scripts.
    * If you want to create a custom term label that differs from the one specified by the pattern, enter it into the 'defined_class_name' column; otherwise, leave it blank.
* Save the TSV file.

Add phenotype patterns to the XPO repository.
* To add new classes to a pattern not previously used by the XPO, first look for the pattern in [uPheno](https://github.com/obophenotype/upheno). If the one you need exists, create a new TSV file corresponding to the pattern and add the PURL of the uPheno YAML file to the `/path/to/xenopus-phenotype-ontology/src/patterns/dosdp-patterns/external.txt` file. (More details to come.)
* Add new terms to the TSV file as described above.

Request a new phenotype pattern.
* If an adequate pattern does not exist in uPheno, create one and make a pull request (details to come).

Run the pre-processing pipeline.
* Merge any pull requests on GitHub you think should be merged.
* Make sure you pull all changes to your local XPO repo with `git pull`.
* Open a terminal.
* Run `docker pull obolibrary/odkfull`. This updates the current Ontology Development Kit (ODK) you have installed to the latest version.
* In the terminal go to the patterns directory: `cd /path/to/xenopus-phenotype-ontology/src/patterns/`.
* Run `sh run.sh make xpo_pattern_pipeline` (`sh run.sh` wraps the call into the ODK).
  * If this is the very first time you run the pipeline, it is possible (but should not happen) that `make` complains that 'no file exists' or similar about certain goals, for example `reserved_iris.txt`. In all these cases, it is sufficient to create an empty file in the correct location, for example using `touch reserved_iris.txt`.
  * This runs the automated pipeline that:
    * Downloads the XAO and adds abnormal and abnormalMorphology phenotypes for all XAO classes except the ones you have blacklisted.
    * For all TSV files, add XPO IDs where any are missing.
    * Fill in missing IRIs in all TSV files were you left the 'defined_classes' column blank.

Run the release pipeline.
* To generate a new set of release files, go to ontology directory: `cd /path/to/xenopus-phenotype-ontology/src/ontology/`.
* Run `sh run.sh make prepare_release`.
  * When this is done, create a new branch, and commit all changed files to the new branch.
  * Publish the branch on GitHub and create a pull request.
* To regenerate everything from scratch, use `-B` whenever you do a `make` command, e.g.: `sh run.sh make prepare_release -B`.
