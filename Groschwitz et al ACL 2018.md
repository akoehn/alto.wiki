# AMR dependency parsing with a typed semantic algebra (Groschwitz et al ACL 2018) #

## Preprocessing pipeline ##

To prepare the corpora, follow these steps:

(1) **Make sure everything's in the right place.** You should have our bash scripts and the Alto jar file all in the same folder, call it `yourfolder`. You should also have the corpora you want downloaded, and they should have subdirectories called `train, dev,` and `test`. If you downloaded everything from here, it should unzip to a directory with the correct structure. 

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