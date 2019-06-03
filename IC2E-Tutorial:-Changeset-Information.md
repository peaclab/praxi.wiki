# Tutorial Changesets
This page exists to provide information about the changeset data provided for use in the [Praxi IC2E tutorial](https://github.com/deltasherlock/praxi/wiki/IC2E-Tutorial). 

### Clean vs. Dirty Changesets
Sample changesets were collected in one of two experimental configurations. "Clean" changesets were recorded during software installations performed under specific conditions meant to collect "pure" filesystem footprints. This consists of executing a "pre-run" prior to changeset collection in which all applications are installed and removed. This ensures that all dependencies are pre-installed so that only the software applications of interest are recorded. 

"Dirty" changesets represent installations performed under more realistic conditions designed to model filesystem noise and typical installation practices. Since no pre-run step is performed before the recording of dirty changesets, many application dependencies are not pre-installed and their installation occurs within the changeset recording period. 

### Multilabel Changesets
Multilabel changesets were created by concatenating 2 to 5 dirty single-label changesets. These "synthetic" changesets were found to be virtually identical to those recorded "organically".

## Demo Changesets
Several directories of changesets were created for use in the Praxi tutorial with the following specifications: 

**Single-label**:
* Train directory (`sl_train`): 20 examples of 50 applications (1000 total changesets, clean)
* Test directory (`sl_test`): 5 examples of the same 50 applications (250 total changesets, dirty)

**Multi-label**:
* Train directory (`ml_train`): 1000 multilabel changesets each containing 2 to 5 application installations 
* Test directory (`ml_test`): 250 multilabel changesets each containing 2 to 5 application installations

**Iterative**: 
* Train directories:
    * `it_init`: `sl_train` directory with all examples of `zsh`, `marisa`, and `wordpress` removed (940 total changesets)
    * `it_add`: all changesets removed from `sl_train` to create `it_init` (i.e., 20 examples of `zsh`, `marisa`, and `wordpress`
* Test directory (`sl_test`): same test directory used for the single-label experiments

All of the changesets were converted to tagsets with `tagset_gen.py` prior to the tutorial in order to save time. The tagsets are in the `demo_tagsets` folders and are named identically to the corresponding changesets with an added `_tag` added to each directory name. 
