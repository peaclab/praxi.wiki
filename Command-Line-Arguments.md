## Generating Tagsets: tagset_gen.py
The tagset generation file has the following command line options:
* -c  [directory path]
    * changeset directory (**REQUIRED**)
* -t [directory path]
    * desired tagset directory (creates a directory in the working directory by default)

## Running Experiments: main.py

This file has a lot more options to play with. The command line flag options are as follows: 
* -t  [directory path]
    * training data directory
* -s [directory path]
    * testing data directory (**note that Praxi does not expect a testing directory when performing cross validation experiments**)
* -o [directory path]
    * desired output directory (default provided)
* -w “args”
    * Vowpal Wabbit arguments (default provided)
* -m/--multi
    * switch to multi-label experiment (single-label by default)
* -f 
    * output full results (default is result summary)
* -n [number of folds]
    * for cross validation, indicated desired number of folds
* -v 
    * Adding this flag provides a more detailed log file of runtime events (default: just errors and warnings recorded)
* -l
    * Prints the actual and predicted labels for all misidentified tagsets (only works for field tests)
* -i
    * raise this flag if you are performing an iterative experiment; the model file and classifier instance will be saved (in .vw and .p files, respectively) to the working directory (**iterative testing not currently supported for multilabel experiments**) 
* -p [classifier file name]
    * use this flag to provide a previous model to be incrementally trained 

Note: iterative training will occur with both the `-i` 
