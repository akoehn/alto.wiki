# AMR dependency parsing with a typed semantic algebra (Groschwitz et al ACL 2018) #

## Preprocessing pipeline ##

To prepare the corpora, follow these steps:

(1) **Make sure everything's in the right place.** You should have the bash script `prepareACL2018data.sh` and the Alto jar file (version SNAPSHOT-2.3) all in the same folder, call it `yourfolder`. You can download these files from our [downloads page](https://bitbucket.org/tclup/alto/downloads/), or compile Alto yourself (this documentation is written for commit `d0a06fe`) and copy the script from below.

You should also have the AMR corpora you want downloaded, and they should have subdirectories called `training`, `dev,` and `test` (this is e.g. the case in the LDC corpora in the subfolder `data/amrs/split/`). We will refer to this location as `<path-to-corpora>` below.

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