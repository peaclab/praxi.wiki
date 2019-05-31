## Welcome to the Praxi wiki!

Follow this link if you are here for the [IC2E tutorial](https://github.com/deltasherlock/praxi/wiki/IC2E-Tutorial)

Praxi is a software discovery tool intended to assist software discovery in cloud systems. With cloud computing's increased prevalence in industry and research settings, monitoring the software present on large cloud servers is becoming more and more critical in ensuring their compliance, security, and efficiency. Praxi is an innovative method of software discovery combining the strengths of previous learning-based ([DeltaSherlock](https://github.com/deltasherlock/utility-package/wiki)) and practice-based ([Columbus](https://ieeexplore.ieee.org/document/7923788)) techniques, resulting in a fast and accurate way to track applications installed or modified on cloud servers. 

### High Level Overview
1. **Create Changesets**: Record observations of a system during a certain event (ex. a software (un)installation, kernel update, database backup) and save these to .yaml files known as **changesets**
2. **Convert to Tagsets**: Use the practice-based analyzer [Columbus](https://ieeexplore.ieee.org/document/7923788) to convert changesets into **tagsets**, lists of strings, or “tags”, made up of the most frequent longest-common-prefix string tokens found in a filesystem tree
3. **Train a Classifier**: Once you have a sufficient number of labeled tagsets, use them to train a [Vowpal Wabbit](https://github.com/VowpalWabbit/vowpal_wabbit/wiki) (VW) machine learning model
4. **Make Predictions**: Pass unlabeled tagsets into the classifier to obtain predictions

![praxi_workflow_final](https://user-images.githubusercontent.com/18174572/58730691-d7d92a00-83ba-11e9-9bd5-89d910a79dda.png)

This repository contains everything you will need to start using Praxi. 

