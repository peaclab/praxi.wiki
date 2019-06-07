# Welcome to the IC2E Praxi Tutorial
In this tutorial, we will see a glimpse of how Praxi can be useful in cloud analytics. We will cover the following topics:
* **Training, Testing and Saving a Model**
* **Recording a Changeset**
* **Converting Changesets to Tagsets**
* **Iteratively Training an Existing Model**

**Note**: This brief tutorial is intended to provide you with a brief overview of the tools that Praxi offers. For a more in-depth look, see the [comprehensive tutorial](https://github.com/deltasherlock/praxi/wiki/Comprehensive-Tutorial).

## Quick Workflow Overview 
If you've read the [home](https://github.com/deltasherlock/praxi/wiki) page of this wiki, you will likely remember that Praxi identifies software by first recording **changesets**, lists of file paths representing every file that is created, modified, or deleted during a certain time period. To generate relevant training data, we record changesets during the download of specific programs and then label them with the program name (for more information on changesets, see [this](https://github.com/deltasherlock/praxi/wiki/Tutorial:-Changeset-Information) page). 

The next step is to convert these changesets to **tagsets** using a module called [Columbus](https://ieeexplore.ieee.org/document/7923788). Tagsets are the objects that are actually used in the testing and training of the machine learning algorithm [Vowpal Wabbit](https://github.com/VowpalWabbit/vowpal_wabbit/wiki) (VW), which Praxi uses to develop its models. Instead of containing filepaths for every file added/modified during an installations as changesets do, tagsets hold a tokenized list of all the directory and filenames of which each file path consists. 

Once the labeled tagsets are generated, they can be passed into VW to train a model, and the accuracy of this model can be evaluated by testing how well it does predicting the labels of another set of tagsets on which it is not trained. 

## Training Your First Model
Say you are tasked with maintaining the efficiency of security of a cloud server and you discover that the newest versions of `zsh`, `marisa`, and `wordpress`, three very common applications, contain bugs resulting in a security vulnerabilities. You need to be able to detect if a VM on the server installs one of these programs so you take measures to neutralize the threat. Luckily, Praxi can make this process simple.

Let's jump right in and train our first model. We have provided a few directories containing tagsets that we will work with. We will be training an iterative model. Iterative training is invaluable extremely useful because it eliminates the need to retrain a model from scratch every time you want to add new data. A model can be saved to a file and then retrained with additional examples at any point. 

Before we continue, run the following in the terminal to make sure you are in the proper directory. 

    cd ~/praxi/demo

The initial tagsets we will be training on are contained in `demo_tagsets/iter_init`. If we list the contents of that directory searching specifically for `zsh`, `marisa`, and `wordpress`:

    ls demo_tagsets/iter_init/*zsh*
    ls demo_tagsets/iter_init/*marisa*
    ls demo_tagsets/iter_init/*wordpress*

We will see there are no example tagsets of any of these applications. Thus, we will expect a model trained with these data to not be able to accurately predict labels for test tagsets for any of these three applications. Let's verify this expectation. We will test our model on the tagsets located in the directory ``. If we run the same command as before on our test directory to check for instances of our three programs of interest:

    ls demo_tagsets/sl_test_tag/zsh*

    demo_tagsets/sl_test_tag/zsh.18607.rp.ubx.ts.tag  demo_tagsets/sl_test_tag/zsh.24191.rp.ubx.ts.tag
    demo_tagsets/sl_test_tag/zsh.19109.rp.ubx.ts.tag  demo_tagsets/sl_test_tag/zsh.28208.rp.ubx.ts.tag
    demo_tagsets/sl_test_tag/zsh.21011.rp.ubx.ts.tag
    
    ls demo_tagsets/sl_test_tag/marisa*

    demo_tagsets/sl_test_tag/marisa.20036.rp.ubx.ts.tag  demo_tagsets/sl_test_tag/marisa.26684.rp.ubx.ts.tag
    demo_tagsets/sl_test_tag/marisa.21066.rp.ubx.ts.tag  demo_tagsets/sl_test_tag/marisa.28179.rp.ubx.ts.tag
    demo_tagsets/sl_test_tag/marisa.21748.rp.ubx.ts.tag

    ls demo_tagsets/sl_test_tag/wordpress*

    demo_tagsets/sl_test_tag/wordpress.100083.mi.ubx.ts.tag
    demo_tagsets/sl_test_tag/wordpress.100392.mi.ubx.ts.tag
    demo_tagsets/sl_test_tag/wordpress.98217.mi.ubx.ts.tag
    demo_tagsets/sl_test_tag/wordpress.99361.mi.ubx.ts.tag
    demo_tagsets/sl_test_tag/wordpress.99455.mi.ubx.ts.tag

We see that there are examples of these applications.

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

A warning will also print because the program tried to calculate performance statistics with inefficient data from the three applications that were never predicted since our model was not trained on them. 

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

## Recording a Changeset 
What we need to do is provide our model with examples of the applications `zsh`, `marisa`, and `wordpress` so it will be able to subsequently recognize them. Let's try making one ourselves. We will record a changeset during the download of `zsh` and then use it (along with some others) to retrain our model.

Open up a second terminal (we will need both for the recording process). We will put our new changeset in the directory `new_changesets`, which already has some examples of our three apps of interest. Run the following command: 

    ./cs_rec.py -t new_changesets -l zsh

If you get a permissions error, run `sudo su` and then try the following command again. Now you will be running as root.  

The argument `-t` is the directory in which you would like to save the new changeset and the `-l` argument is the label you will assign to it. You should now see the following printed to the terminal:

    Recording started
    Press Enter to continue...

Now switch to the other terminal and install `zsh` with the following command:

    sudo apt install zsh

Once the installation has finished, go back to the other terminal and hit `enter`. This will end the recording and save the changeset file to the `new_changesets` folder. (If you ran as root, type `exit` before you continue). If you look in the folder (`cd demo_changesets/new_changesets`), you will see our new changeset named `zsh-0.txt`. Let's quickly change the naming conventions so it will look more like the others (specifically, we should give it a unique ID).

    mv zsh-0.txt zsh.11111.yaml

Now we have the changesets we need to retrain our model. Return to the `demo` directory before continuing (`cd ../..`).

## Converting to Tagsets
We now need to convert our changesets into tagsets, the format accepted by the machine learning tool VW. We will use the `tagset_gen.py` file to convert all of the changesets in `new_changesets` to the currently empty directory `demo_tagsets/init_add`. To do this, run:

    ./tagset_gen.py -c demo_changesets/new_changesets -t demo_tagsets/iter_add

You can confirmed this worked by running `ls demo_tagsets/iter_add/`. There should be 61 tagsets (and one log file) with examples of `marisa`, `wordpress`, and `zsh`.

## Retraining our Model
We are finally ready to retrain our model. We will use the tagsets in `iter_add/` for training. The `-p` argument allows us to pass in a previously trained model to iteratively train.

    ./demo_main.py -t demo_tagsets/iter_add -s demo_tagsets/sl_test_tag -o results -p iter_model.p

Now when we look at the prediction results (`iter_exp_summary-1.txt`):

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

