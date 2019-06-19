# Welcome to the IC2E Praxi Tutorial
In this tutorial, we will see a glimpse of how Praxi can be useful in cloud analytics. We will cover the following topics:
* **Recording a Changeset**
* **Converting Changesets to Tagsets**
* **Training, Testing and Saving a Model**
* **Iteratively Training an Existing Model**

**Note**: This brief tutorial is intended to provide you with a overview of the tools that Praxi offers. For a more in-depth look, see the [comprehensive tutorial](https://github.com/deltasherlock/praxi/wiki/Comprehensive-Tutorial). The tutorial also assumes a rudimentary familiarity with Linux. 

## Quick Workflow Overview 
If you've read the [home](https://github.com/deltasherlock/praxi/wiki) page of this wiki, you will likely remember that Praxi identifies software by first recording **changesets**, lists of file paths representing every file that is created, modified, or deleted during a certain time period. To generate relevant training data, we record changesets during the download of specific programs and then label them with the program name (for more information on changesets, see [this](https://github.com/deltasherlock/praxi/wiki/Tutorial:-Changeset-Information) page). 

The next step is to convert these changesets to **tagsets** using a module called [Columbus](https://ieeexplore.ieee.org/document/7923788). Tagsets are the objects that are actually used in the testing and training of the machine learning algorithm [Vowpal Wabbit](https://github.com/VowpalWabbit/vowpal_wabbit/wiki) (VW), which Praxi uses to develop its models. Instead of containing filepaths for every file added/modified during an installations as changesets do, tagsets hold a tokenized list of all the directory and filenames of which each file path consists. 

Once the labeled tagsets are generated, they can be passed into VW to train a model, and the accuracy of this model can be evaluated by testing how well it does predicting the labels of another set of tagsets on which it is not trained. 

## Recording a Changeset
Before we continue, run the following in the terminal to make sure you are in the proper directory. 

    cd ~/praxi/demo

First let's just try recording a changeset using the `cs_rec.py` file you will find in the `demo` directory. We will record the installation of the python package `pandas`.

Open up a second terminal (we will need two for the recording process). We will put our new changeset in our working directory. Run the following command: 

    ./cs_rec.py -t . -l pandas

The argument `-t` is the directory in which you would like to save the new changeset and the `-l` argument is the label you will assign to it. You should now see the following printed to the terminal:

    Recording started
    Press Enter to continue...

Now switch to the other terminal and install `pandas` with the following command:

    pip3 install pandas --user

Once the installation has finished, go back to the other terminal and hit `enter`. This will end the recording and save the changeset file to the `demo` directory. If you type `ls`, you will see our new changeset named `pandas-0.yaml`. 

You've successfully recorded a changeset! In practice, this process would be automated, but this is the basic process through which each automated changeset recording is completed. 

## Converting Changesets to Tagsets
Now that you know how to record changesets, the next step is to understand how to convert them to tagsets, the format accepted by the machine learning tool VW. We will use the `tagset_gen.py` file to convert all of the changesets in `demo_changesets/new_changesets` to the currently empty directory `demo_tagsets/new_tagsets`. To do this, first we must create a directory for the tagsets that we will create:

    mkdir demo_tagsets/new_tagsets

Now, run:

    ./tagset_gen.py -c demo_changesets/new_changesets -t demo_tagsets/new_tagsets

You can confirmed this worked by running `ls demo_tagsets/new_tagsets/`. There should be 60 tagsets (and one log file) with examples of `marisa`, `wordpress`, and `zsh`. Each one contains a dictionary storing the label for the tagset and a list of every tag and its frequency. We will come back to these tagsets later in the tutorial.

## Training Your First Model
Say you are tasked with maintaining the efficiency and security of a cloud server and you discover that the newest versions of `zsh`, `marisa`, and `wordpress`, three very common applications, contain bugs resulting in security vulnerabilities. You need to be able to detect if a VM on the server installs one of these programs so you can take measures to neutralize the threat. Luckily, Praxi can make this process simple.

Let's jump right in and train our first model. We have provided a few directories containing tagsets that we will work with. We will train an iterative model. Iterative training is extremely useful because it eliminates the need to retrain a model from scratch every time you want to add new data. A model can be saved to a file and then retrained with additional examples at any point. 

The initial tagsets we will be training on are contained in `demo_tagsets/iter_init`. If we list the contents of that directory searching specifically for `zsh`, `marisa`, and `wordpress`:

    $ ls demo_tagsets/iter_init/*zsh*

    ls: cannot access 'demo_tagsets/iter_init/*zsh*': No such file or directory

    $ ls demo_tagsets/iter_init/*marisa*

    ls: cannot access 'demo_tagsets/iter_init/*marisa*': No such file or directory

    $ ls demo_tagsets/iter_init/*wordpress*

    ls: cannot access 'demo_tagsets/iter_init/*wordpress*': No such file or directory

We will see there are no example tagsets of any of these applications. Thus, we will expect a model trained with these data to not be able to accurately predict labels for test tagsets for any of these three applications. Let's verify this expectation. We will test our model on the tagsets located in the directory `demo_tagsets/sl_test_tag`. If we run the same command as before on our test directory to check for instances of our three programs of interest:

    $ ls demo_tagsets/sl_test_tag/zsh*

    demo_tagsets/sl_test_tag/zsh.18607.rp.ubx.ts.tag  demo_tagsets/sl_test_tag/zsh.24191.rp.ubx.ts.tag
    demo_tagsets/sl_test_tag/zsh.19109.rp.ubx.ts.tag  demo_tagsets/sl_test_tag/zsh.28208.rp.ubx.ts.tag
    demo_tagsets/sl_test_tag/zsh.21011.rp.ubx.ts.tag
    
    $ ls demo_tagsets/sl_test_tag/marisa*

    demo_tagsets/sl_test_tag/marisa.20036.rp.ubx.ts.tag  demo_tagsets/sl_test_tag/marisa.26684.rp.ubx.ts.tag
    demo_tagsets/sl_test_tag/marisa.21066.rp.ubx.ts.tag  demo_tagsets/sl_test_tag/marisa.28179.rp.ubx.ts.tag
    demo_tagsets/sl_test_tag/marisa.21748.rp.ubx.ts.tag

    $ ls demo_tagsets/sl_test_tag/wordpress*

    demo_tagsets/sl_test_tag/wordpress.100083.mi.ubx.ts.tag
    demo_tagsets/sl_test_tag/wordpress.100392.mi.ubx.ts.tag
    demo_tagsets/sl_test_tag/wordpress.98217.mi.ubx.ts.tag
    demo_tagsets/sl_test_tag/wordpress.99361.mi.ubx.ts.tag
    demo_tagsets/sl_test_tag/wordpress.99455.mi.ubx.ts.tag

We see that there are examples of these applications. 

Before we do anything else, let's create a directory for any results generated:

    mkdir results

To train our first model, we need to provide the program `demo_main.py` with a training directory using the `-t` flag, a testing directory using the `-s` flag, a results directory with `-r`, and the name we want to give our trained model when we save it. We will also use the `-l` flag, which will print every missed prediction (and the correct label) to the command line (for a guide to all command line flags, see [this](https://github.com/deltasherlock/praxi/wiki/Command-Line-Arguments) page). Run the following command:

    ./demo_main.py -t demo_tagsets/iter_init -s demo_tagsets/sl_test_tag -o results -i iter_model.vw -l

The following should have printed to the terminal:

    Misclassified labels:
    label: zsh prediction: lynx
    label: marisa prediction: tree
    label: marisa prediction: powertop
    label: marisa prediction: tree
    label: zsh prediction: lynx
    label: zsh prediction: lynx
    label: wordpress prediction: nmap
    label: marisa prediction: powertop
    label: wordpress prediction: nmap
    label: wordpress prediction: nmap
    label: wordpress prediction: nmap
    label: zsh prediction: lynx
    label: wordpress prediction: nmap
    label: marisa prediction: tree
    label: zsh prediction: lynx

A warning will also print because the program tried to calculate performance statistics with inefficient data from the three applications that were never predicted (since our model was not trained on them). 

The information about what labels we missed is useful, but to get a complete picture of how the model performed, we should look in the `results` folder.

    cd results 

This directory will now contain three files: `iter_exp_summary-0.txt`, `iterative_test-0.p`, and `praxi_exp-0.log`. The `iter_exp_summary-0.txt` contains performance statistics for the testing of the model that we performed by typing `less iter_exp_summary-0.txt`:

    ITERATIVE EXPERIMENTAL REPORT:
    Generated Wed Jun  5 11:32:08 2019

    LABEL COUNT : 50

    EXPERIMENT WITH 250 TEST CHANGESETS
    F1 SCORE : 0.919 weighted
    PRECISION: 0.907 weighted
    RECALL   : 0.940 weighted
 
    Preds: 250
    Hits: 235
    Misses: 15

Precision, recall and F1 score are standard performance metrics used to evaluate machine learning models. You can read more about precision and recall [here](https://en.wikipedia.org/wiki/Precision_and_recall) and F1 score [here](https://en.wikipedia.org/wiki/F1_score). Hit `q` to exit this view. 

The `iterative_test-0.p` file is a [pickle](https://docs.python.org/3/library/pickle.html) file containing a list of tuples holding the true and predicted labels for the test tagsets, and `praxi_exp-0.log` is a log file containing runtime comments generated while the program was running. The file you just generated contains nothing since the default verbosity of log messages only includes warn and error messages, which did not occur. For more detailed logs, include the flag -v when you run demo_main.py. 

Since this model is unable to identify instances of `zsh`, `marisa`, or `wordpress`, it will not be very useful in solving our problem. Let's see what we can do to make our model more effective. Return to the `demo` folder before moving on by typing `cd ..`.

## Retraining our Model
In order to retrain our model to effectively classify instances of `zsh`, `marisa`, and `wordpress`, we need to supply it with examples of the applications. We have provided some in the directory of tagsets we generated earlier in the tutorial, `demo_tagsets/new_tagsets`. If we train the model with these examples, it should be able to recognize the three apps. 

The `-p` argument allows us to pass in a previously trained model to iteratively train. Run the following command:

    ./demo_main.py -t demo_tagsets/new_tagsets -s demo_tagsets/sl_test_tag -o results -p iter_model.p

Now when we look at the prediction results (`less results/iter_exp_summary-1.txt`):

    SINGLE LABEL EXPERIMENTAL REPORT:
    Generated Mon Jun  3 13:57:19 2019

    LABEL COUNT: 50

    EXPERIMENT WITH 250 TEST CHANGESETS
    F1 SCORE : 1.000 weighted
    PRECISION: 1.000 weighted
    RECALL   : 1.000 weighted

    Preds: 250
    Hits: 250
    Misses: 0

We can see that our model was able to correctly identify all of the tagsets! So, by retraining our initial model on examples of `zsh`, `marisa`, and `wordpress`, we improved its ability to identify these three applications when tested. 

Congratulations, you have completed this tutorial! :) 