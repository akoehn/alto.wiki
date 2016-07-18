This page explains the use of the adaptive importance sampling tools that are included in Alto.

The evaluation data and results from our paper at the ACL 2016 Workshop on statstical NLP and weighted automata are available on [the page for those experiments](StatFSMPaperSite).

## Adaptive Importance Sampler ##

The core class for adaptive importance sampling is de.up.ling.irtg.sampling.AdaptiveImportanceSampler. There are two methods which can be used to generate a sample: adaSample and adaSampleMinimal. Both implement the same sampling regime, but the former produces a list of all the samples that have been drawn, while the latter only returns the last sample that has been generated during the adaption process. This means that adaSampleMinimal usually uses much less memory. 