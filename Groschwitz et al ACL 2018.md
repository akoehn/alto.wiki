# AMR dependency parsing with a typed semantic algebra (Groschwitz et al ACL 2018) #


This is the PyTorch code used in 'AMR Dependency Parsing with a Typed Semantic Algebra' by Groschwitz et al., to be presented at ACL 2018 (see also https://arxiv.org/abs/1805.11465).
Usage instructions, documentation, and links to pre-/postprocessing code will be provided in the coming weeks.
You can find the slides from the ACL presentation in the [downloads section](https://bitbucket.org/tclup/amr-dependency/downloads/).

# Usage

You can run a tiny toy example as follows:

Download the zipfile https://bitbucket.org/tclup/amr-dependency-test/downloads/amr-dependency-quickstart.zip and unzip it.
In a terminal, change directories into the unzipped directory, and run:



```bash
cd scripts
bash example.sh
```

You will find the results in `example/results/justDidIt/`. 

If you have already pre-processed the data and just want to train and evaluate, run

```bash
cd scripts
bash example-train-eval.sh
```

You will find the results in `example/results/<today's date and time>/`. 

## Real Usage

There are two ways to get our system working, and each has a different license. The first is the quick start method, and because it includes a bunch of other people's code, it's under a XXXX license. The second is to compile the Jar file from source, and to get your own WordNet and Stanford parser, POS tagger, and NER. Maven will get all the dependencies locally on your machine, so this is distributed under a YYYY license. 

### Quick start guide

The quick start version includes a Jar file with dependencies which are under a XXXX license, and parts of WordNet and some Standford NLP files. We therefore release this under a XXXX license as well. If you want to be able to have a YYYY license for our work, you'll want to use the other version.

Download the zipfile https://bitbucket.org/tclup/amr-dependency-test/downloads/amr-dependency-quickstart.zip and unzip it.
In a terminal, change directories into the unzipped directory.

It is in here that you will make a directory `<my-corpus>` for the corpus you're using. An example is included in the folder `example/`. In `<my-corpus>` you should have a directory called `corpus` containing directories `training`, `dev`, and `test`, each containing a text file eg `training.txt`.  This is the format of the LDC AMR corpora, so you just have to put your LCD AMR corpus here and name the parent `corpus`. 
In `<my-corpus>` you also need to put the initial word embeddings. Call the file `embeddings.txt`. See below for a description of the file format.

You probably want to do a quick test run with the mini-example above before you do anything with your real corpus. Once you've checked that that's running correctly, you can run the pipeline on your corpus.

To replicate our results, choose a subdirectory name for the output `<my-output>`, and run

```bash
    bash justDoIt.sh <my-corpus> <my-output>
```

This will preprocess the data, train the model, and evaluate both the dev and test sets. It will use non-joint training for the supertags and dependencies, and if after trying to parse the corpus for N hours there are any unparsed graphs, it will replace them with single-node dummy graphs.

The script that will allow you to control just about everything is `everything.sh`. To see your options, run it with the `-h` option to bring up the help menu:

```console

yourcomputer:scripts you$ bash everything.sh -h
Everything from preprocessing through evaluation. 

 Required arguments: 
 
	 -m main directory where corpus lives 
	 -s subdirectory of maindir/results/ where the action takes place 
options: 
	 -j joint training (flag; default false) 
	 -f final run: include test corpus in eval (flag; default false) 
	 -p parser (projective-parser (default), mixed, or jamr-style) 
	 -t tags (default tags) 
	 -e edges (default edges) 
	 -g string algebra (StringAlgebra (default), TupleAlgebra, or StringWrapAlgebra) 
	 -u check for unparsed graphs 
	 -x don't rerun the preprocessing (only use if you have the preprocessing done) 
	 -b number of batches (default 50) 
	 -n number of epochs (default 50) 
	 -c config file suffix, not including hyphen. eg with joint training, -c "mine" uses configJoint-mine.yaml. (default "", yielding eg configJoint.yaml) 
	 -l learning rate (default 0.004) 
	 -y suffix for docker-train yml files, not including hyphen. eg with joint training, -y "mine" uses docker-joint-train-mine.yml. (default "", yielding eg docker-joint-train.yml)
	 -h bring up this menu

```

You only need to preprocess the data once. Once you have, you should always call `everything.sh` with the `-x` option to avoid wasting time reprocessing it. 

All the defaults in `everything.sh` are the ones we used: if you don't use the option, it'll automatically use our value. 



### Changing the docker files (-c and -y options)

If you change the docker config files, save them with a suffix and use the `-c` option to call the right config files. For example, if you change `configTags.yaml` then save it as, eg, `configTags-changed.yaml`, and use the option `-c "changed"`. If you're doing non-joint trianing, you'll also have the save a version of the edges config file with the same suffix: `configEdges-changed.yaml`, even if you didn't change it.

If you change the docker training files, save them with a suffix and use the `-y` option to call the right config files. For example, if you change `docker-tags-train.yml` and then save it as, eg `docker-tags-train-changed.yml`, then use the option `-y changed`. If you're doing non-joint training, you'll also have to save a version of the edges training file with the same suffix: `docker-edges-train-changed.yml`, even if you didn't change it.

If you change the other docker files (eg `docker-tags-predict.yml`) and give them a different name, then you need to change them in the bash script `train-eval-exp.sh` at the top of the file.

The output will appear in `<my-corpus>/results/<my-output>/`. In this directory you will also find a file `varLog` with a record of all the parameters (such as learning rate) and the environmental variable settings. 


# Files

## Embeddings

I don't know what these are supposed to look like.






# The preprocessing part of the pipeline #

To prepare the corpora, follow these steps:

You should have the AMR corpora you want downloaded, and they should have subdirectories called `training`, `dev,` and `test` (this is e.g. the case in the LDC corpora in the subfolder `data/amrs/split/`).

(1) 

(2) **Resources:** You should have 

* **Stanford POS** tagger `english-bidirectional-distsim.tagger`: to get this file, visit [https://nlp.stanford.edu/software/tagger.html](https://nlp.stanford.edu/software/tagger.html#Download), download the English POS tagger, unzip it, and get the file from `models/` 
* **Stanford NER** tagger `english.conll.4class.distsim.crf.ser.gz`: to get this file, visit [https://nlp.stanford.edu/software/CRF-NER.html](https://nlp.stanford.edu/software/CRF-NER.html#Download) and download the NER. Unzip it and get the file from `classifiers/`
* **Stanford parser** PCFG englishPCFG.txt: to get this file, visit [https://nlp.stanford.edu/software/lex-parser.html](https://nlp.stanford.edu/software/lex-parser.html), download the parser, and follow [https://nlp.stanford.edu/software/parser-faq.html#models](https://nlp.stanford.edu/software/parser-faq.html#models) FAQ 40 to generate the text file
* **Wordnet** `dict/` folder: to get WordNet, go to [https://wordnet.princeton.edu/download/current-version](https://wordnet.princeton.edu/download/current-version) and download the latest version (we used 3.0). 

(3) Make sure you have a subdirectory of `yourfolder` called `data` and put (symbolic links to):

* the POS tagger file `english-bidirectional-distsim.tagger`
* the NER file `english.conll.4class.distsim.crf.ser.gz`
* the PCFG text file `englishPCFG.txt`
* a subdirectory called `wordnet` with the `dict/` directory from your WordNet. (i.e. `data/wordnet/dict/`)

`ls data/` should look like this:

```
yourfolder you$ ls data
english-bidirectional-distsim.tagger	englishPCFG.txt
english.conll.4class.distsim.crf.ser.gz	wordnet
```

Optionally, you can instead change these locations in `prepareACL2018data.sh`, parameters `posTagger, nerTagger, PCFG, wordnet`.

(4) (Optional) **Check the built-in parameters in the bash script:** You might want to look at `prepareACL2018data.sh` and make sure you're happy with the number of threads it'll try to use (default `threads=50`), the memory limit (default `memLimit=600G`), how long it'll keep trying to train before stopping (default `trainMinuteLimit=600`), and how long it'll keep trying to parse the dev set (default `devMinuteLimit=20`)

(5) **Run prepareACL2018data.sh**

* Open a terminal and `cd` to `yourfolder`
* type 

```bash prepareACL2018data.sh <path-to-corpora> <path-to-output-folder>```

Where `<path-to-corpora>` is where you put your corpora and `<path-to-output-folder>` is where you want to put all the output of everything we're going to do

This should print little messages like `copying training alto corpus to baseline location`, and will end with `everything is in <path-to-output-folder>`. Error messages are piped to log files inside the structure of your output folder.

## File descriptions ##

A description of the files produced by this pipeline can be found [here](https://bitbucket.org/tclup/alto/wiki/Data%20format%20of%20the%20Alto%20AMR%20pre-processor%20and%20aligner).

## Bash script ##

This is the `prepareACL2018data.sh` script.


```
#!bash

#!/bin/bash

rawAMRCorpus=$1 # folder containing the raw corpus as if just downloaded from the website

# folder containing the alto corpora (train, dev and test folders; will use versions $NNdataCorpusName for input to neural network (i.e. the constraints) and $evalDataCorpusName for evaluation input
# TODO move the following to the appropriate script: 'path to the folder containing train, dev and test folders (usually PATH_TO_CORPUS/data/amrs/split/)'

outputPath=$2 # path to the output folder for the constraints and evaluation input(this will generate train and dev folders inside)

# make subdirectories in the output directory
mkdir -p $outputPath/train/nnData  # neural network (NN) training input
mkdir -p $outputPath/nnDev/nnData  # NN dev set (to optimise the epoch)
mkdir $outputPath/dev              # dev input for evaluation
mkdir $outputPath/test             # test input for evaluation
mkdir $outputPath/baseline         # folder for baseline data (same process, but here, we do not need to remove long-range reentrant edges)
mkdir $outputPath/baseline/train   # NN training input
mkdir $outputPath/baseline/nnDev   # NN dev set; use normal dev and test set also for evaluation of the baseline.

NNdataCorpusName="namesDatesNumbers_AlsFixed_sorted.corpus"  # from which we get the NN training data
evalDataCorpusName="finalAlto.corpus"                        # from which we get the dev and test evaluation data
trainMinuteLimit=600                                         # limit for generating NN training data
devMinuteLimit=20                                            # limit for geneating NN dev data
threads=50
memLimit=600G
posTagger="data/english-bidirectional-distsim.tagger"
nerTagger="data/english.conll.4class.distsim.crf.ser.gz"
PCFG="data/englishPCFG.txt"
wordnet="data/wordnet/dict/"
#wordnet="/proj/corpora/wordnet/3.0/dict/"

# TODO raw training data, preprocess, alto format.
preprocessTrainCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtools.datascript.RawAMRCorpus2TrainingData -i $rawAMRCorpus/training/ -o $outputPath/train/ -g $PCFG --corefSplit -t $threads --minutes $trainMinuteLimit -w $wordnet -pos $posTagger >$outputPath/train/preprocessLog 2>&1"
printf "preprocessing training set and putting it into Alto-readable format\n"
echo $preprocessTrainCMD
eval $preprocessTrainCMD

# TODO same for nndev
preprocessNNDevCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtools.datascript.RawAMRCorpus2TrainingData -i $rawAMRCorpus/dev/ -o $outputPath/nnDev/ -g $PCFG --corefSplit -t $threads --minutes $devMinuteLimit -w $wordnet -pos $posTagger >$outputPath/nnDev/preprocessLog 2>&1"
printf "\npreprocessing NNdev set (dev set for neural network optimisation) and putting it into Alto-readable format\n"
echo $preprocessNNDevCMD
eval $preprocessNNDevCMD


# get the dependency trees for the training set
trainCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtagging.DependencyExtractorCLI -c $outputPath/train/$NNdataCorpusName -li $trainMinuteLimit -o $outputPath/train/nnData/ -pos $posTagger -t $threads >$outputPath/train/nnData/log 2>&1"
printf "\ngenerating dependency trees for the train set\n"
echo $trainCMD
eval $trainCMD


#get the dependency trees for the dev set
devCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtagging.DependencyExtractorCLI -c $outputPath/nnDev/$NNdataCorpusName -li $devMinuteLimit -o $outputPath/nnDev/nnData/ -pos $posTagger -t $threads -v $outputPath/train/nnData/ >$outputPath/nnDev/nnData/log 2>&1"
printf "\ngenerating dependency trees for the dev set, using graph strings from the training set\n"
echo $devCMD
eval $devCMD

# baseline training data
printf "\ncopying training alto corpus to baseline location\n"
cp $outputPath/train/finalAlto.corpus $outputPath/baseline/train/
preprocessBaselineTrainCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtools.datascript.RawAMRCorpus2TrainingData --step 2 -i $rawAMRCorpus/training/ -o $outputPath/baseline/train/ -g $PCFG -t $threads --minutes $trainMinuteLimit -w $wordnet -pos $posTagger >$outputPath/baseline/train/preprocessLog 2>&1"
printf "preprocessing baseline training input data\n"
echo $preprocessBaselineTrainCMD
eval $preprocessBaselineTrainCMD
nnInputBaselineTrainCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtagging.BaselineExtractor $outputPath/baseline/train/ $NNdataCorpusName $posTagger $>$outputPath/baseline/train/extractorLog 2>&1"
printf "\ngenerating baseline training input data\n"
echo $nnInputBaselineTrainCMD
eval $nnInputBaselineTrainCMD

# baseline dev data
printf "\ncopying dev alto corpus to baseline location\n"
cp $outputPath/nnDev/finalAlto.corpus $outputPath/baseline/nnDev/
preprocessBaselineDevCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtools.datascript.RawAMRCorpus2TrainingData --step 2 -i $rawAMRCorpus/dev/ -o $outputPath/baseline/nnDev/ -g $PCFG -t $threads --minutes $trainMinuteLimit -w $wordnet -pos $posTagger >$outputPath/baseline/nnDev/preprocessLog 2>&1"
printf "preprocessing baseline dev data\n"
echo $preprocessBaselineDevCMD
eval $preprocessBaselineDevCMD
nnInputBaselineDevCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtagging.BaselineExtractor $outputPath/baseline/nnDev/ $NNdataCorpusName $posTagger $>$outputPath/baseline/nnDev/extractorLog 2>&1"
printf "\ngenerating baseline dev data\n"
echo $nnInputBaselineDevCMD
eval $nnInputBaselineDevCMD


# Raw dev and test to Alto format

# dev set
devRawCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtools.datascript.FullProcess $rawAMRCorpus/dev/ $outputPath/dev/ $PCFG >$outputPath/dev/preprocessLog 2>&1"
printf "\nconverting dev set to Alto format for evaluation\n"
echo $devRawCMD
eval $devRawCMD

# test set
testRawCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtools.datascript.FullProcess $rawAMRCorpus/test/ $outputPath/test/ $PCFG >$outputPath/test/preprocessLog 2>&1"
printf "\nconverting test set to Alto format for evaluation\n"
echo $testRawCMD
eval $testRawCMD

# dev eval input data preprocessing
devEvalCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtools.datascript.MakeDevData $outputPath/dev/ $outputPath/dev/ $posTagger $nerTagger >$outputPath/dev/log 2>&1"
printf "\ngenerating evaluation input (full corpus) for dev data\n"
echo $devEvalCMD 
eval $devEvalCMD

# test eval input data preprocessing
testEvalCMD="java -Xmx$memLimit -cp alto-2.3-SNAPSHOT-jar-with-dependencies.jar de.saar.coli.amrtools.datascript.MakeDevData $outputPath/test/ $outputPath/test/ $posTagger $nerTagger >$outputPath/test/log 2>&1"
printf "\ngenerating evaluation input (full corpus) for test data\n"
echo $testEvalCMD 
eval $testEvalCMD

printf "\neverything is in $outputPath\n"

```


# Acknowledgements

Credit goes to Stefan Gruenewald for providing the foundation for this code.