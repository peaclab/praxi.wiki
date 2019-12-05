# Welcome to the Middleware Praxi Tutorial
In this tutorial, we will see a glimpse of how Praxi can be useful in cloud analytics. We will cover the following topics:
* **Training, Testing and Saving a Model**
* **Recording a Changeset**
* **Converting Changesets to Tagsets**
* **Iteratively Training an Existing Model**

![middlewareworkflow](https://user-images.githubusercontent.com/18174572/70254832-bc791e00-1753-11ea-88e1-4660e3798fa8.png)

**Note**: This brief tutorial is intended to provide you with a overview of the tools that Praxi offers. For a more in-depth look, see the [comprehensive tutorial](https://github.com/deltasherlock/praxi/wiki/Comprehensive-Tutorial).

## Quick Workflow Overview 
If you've read the [home](https://github.com/deltasherlock/praxi/wiki) page of this wiki, you will likely remember that Praxi identifies software by first recording **changesets**, lists of file paths representing every file that is created, modified, or deleted during a certain time period. To generate relevant training data, we record changesets during the download of specific programs and then label them with the program name (for more information on changesets, see [this](https://github.com/deltasherlock/praxi/wiki/Tutorial:-Changeset-Information) page). 

The next step is to convert these changesets to **tagsets** using a module called [Columbus](https://ieeexplore.ieee.org/document/7923788). Tagsets are the objects that are actually used in the testing and training of the machine learning algorithm [Vowpal Wabbit](https://github.com/VowpalWabbit/vowpal_wabbit/wiki) (VW), which Praxi uses to develop its models. Instead of containing filepaths for every file added/modified during an installations as changesets do, tagsets hold a tokenized list of all the directory and filenames of which each file path consists. 

Once the labeled tagsets are generated, they can be passed into VW to train a model, and the accuracy of this model can be evaluated by testing how well it does predicting the labels of another set of tagsets on which it is not trained. 

## Tutorial Summary
This tutorial will demonstrate Praxi's iterative training capabilities. We will start by training a model and testing it to show it fails to identify packages (specifically the Python package pandas) to which it was not exposed in the training phase. We will then record our own pandas changeset, convert it into a tagset, and then retrain our model. This new model will be able to identify examples of pandas.

## Training Your First Model
Before you start, make sure you are in the proper directory with the `go_home` command. If this is not your first time running the tutorial, make sure to also run `tutorial_reset` and `pip3 uninstall pandas --yes` to clear old files. 

Say you are tasked with maintaining the efficiency and security of a cloud server and you discover that the newest version of Python's `pandas` package, contains a bug resulting in security vulnerabilities. You need to be able to detect if a VM on the server installs this package so you can take measures to neutralize the threat. Luckily, Praxi makes this process simple.

Let's jump right in and train our first model. We have provided a few directories containing tagsets that we will work with. We will train an iterative model. Iterative training is extremely useful because it eliminates the need to retrain a model from scratch every time you want to add new data. A model can be saved to a file and then retrained with additional examples at any point. 

The initial tagsets we will be training on are contained in `demo_tagsets/iter_init`. If we list the contents of that directory searching specifically for `pandas`:

    $ list_pandas_training_examples

    ls: cannot access 'demo_tagsets/iter_init/*pandas*': No such file or directory

We will see there are no example tagsets of the package. Thus, we will expect a model trained with these data to not be able to accurately predict labels for pandas tagsets. Let's verify this expectation. We will test our model on the tagsets located in the directory `demo_tagsets/sl_test_tag`. If we run the same command as before on our test directory to check for instances of `pandas`:

    $ list_pandas_testing_examples

    test_tags/pandas.0.tag  test_tags/pandas.1.tag  test_tags/pandas.2.tag  test_tags/pandas.3.tag

We see that there are indeed examples. 

To train our first model, run the following command:

    train_first_model

The following should have printed to the terminal:

    Misclassified labels:
    label: pandas prediction: django
    label: pandas prediction: django
    label: pandas prediction: django
    label: pandas prediction: django

A warning will also print because the program tried to calculate performance statistics with inefficient data from the label that was never predicted (since our model was not trained on it). 

The information about what labels we missed is useful, but to get a complete picture of how the model performed, we should look in the `results` folder.

    show_results_1

This command should show:

    ITERATIVE EXPERIMENTAL REPORT:
    Generated Mon Nov 18 19:07:09 2019

    LABEL COUNT : 48

    EXPERIMENT WITH 239 TEST CHANGESETS
    F1 SCORE : 0.977 weighted
    PRECISION: 0.974 weighted
    RECALL   : 0.983 weighted

    Preds: 239
    Hits: 235
    Misses: 4

Precision, recall and F1 score are standard performance metrics used to evaluate machine learning models. You can read more about precision and recall [here](https://en.wikipedia.org/wiki/Precision_and_recall) and F1 score [here](https://en.wikipedia.org/wiki/F1_score). Hit `q` to exit this view. 

Since this model is unable to identify instances of `pandas`, it will not be very useful in solving our problem. Let's see what we can do to make our model more effective.

## Recording a Changeset
We will need to record an example of a `pandas` installation if we want to be able to identify the package. 

Open up a second terminal (we will need two for the recording process) and run the following command: 

    record_pandas &

The `&` tells the shell to run the process in the background. You should see output that looks something like this:

    [1] 798

The `[1]` is the job ID of the command and `798` [process ID](https://en.wikipedia.org/wiki/Process_identifier). We will need the job id later, so make note of it. 

Now that we have an open changeset, we need to record an installation of pandas by installing it. Run:

    install_pandas

Once the installation has finished, we need to close and save the changeset. To do this, run 

    fg [job ID]

To bring the changeset recording script back to the foreground and then hit enter. You should see a message in the terminal that says `Recording stopped`. You can look at your newly recording changeset using the following command:

    view_changeset

You've successfully recorded a changeset! In practice, this step would be automated, but this is the basic process through which each automated changeset recording is completed. 

## Converting Changesets to Tagsets
Now that you have a `pandas` changeset, it needs to be converted to a tagset, the format accepted by the machine learning tool VW. Run the following command to generate the tagset:

    generate_tagset

To see your new tagset, run:

    view_tagset

## Retraining our Model
In order to retrain our model to effectively classify instances of `pandas`, we need to supply it with examples of the package. If we train the model with our new pandas example, it should be able to recognize the package when it appears in the test set. Run the following command:

    retrain_model

Now when we look at the prediction results (`show_results_2`):

    ITERATIVE EXPERIMENTAL REPORT:
    Generated Mon Nov 18 20:16:06 2019

    LABEL COUNT : 48

    EXPERIMENT WITH 239 TEST CHANGESETS
    F1 SCORE : 1.000 weighted
    PRECISION: 1.000 weighted
    RECALL   : 1.000 weighted

    Preds: 239
    Hits: 239
    Misses: 0

We can see that our model was able to correctly identify all of the tagsets! So, by retraining our initial model on examples of `pandas`, we improved its ability to identify this package when tested. 

Congratulations, you have completed this tutorial! :) 

### Command Aliases
* **list_pandas_training_examples**: `ls demo_tagsets/iter_init/*pandas*`
* **list_pandas_testing_examples**: `ls demo_tagsets/test_tags/*pandas*`
* **train_first_model**: `./demo_main.py -t demo_tagsets/iter_init -s demo_tagsets/test_tags -o results -i iter_model.vw -l`
* **show_results_1**: `less results/iter_exp_summary-0.txt`
* **record_pandas**: `./cs_rec.py -t demo_changesets/new_changesets -l pandas`
* **install_pandas**: `pip3 install pandas --user`
* **view_changeset**: `less /demo_changesets/new_changesets/pandas.0.yaml`
* **generate_tagset**: `./tagset_gen.py -c demo_changesets/new_changesets -t demo_tagsets/new_tagsets`
* **view_tagset**: `less /demo_tagsets/new_tagsets/pandas.0.tag`
* **retrain_model** `./demo_main.py -t demo_tagsets/new_tagsets -s demo_tagsets/test_tags -o results -p iter_model.p`
* **show_results_2**: `less results/iter_exp_summary-1.txt`
* **go_home**: `cd ~/praxi/middleware_demo`
* **tutorial_reset**: `rm results/* iter_model* demo_changesets/new_changesets/* demo_tagsets/new_tagsets/*`

For a guide to all command line flags, see [this](https://github.com/deltasherlock/praxi/wiki/Command-Line-Arguments) page).