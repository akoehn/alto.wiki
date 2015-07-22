# Getting Started with ALTO #

The goal of this section of the wiki is teaching you the basics of working with Alto through examples. Once you have worked through the simple problems that are presented here, you can read more details in the other sections of the wiki, or learn to use more advanced features by reading the [tutorials](Tutorials).

## Parsing with a Toy CFG Grammar ##

A good starting point for working with Alto is the task of parsing with context free grammars. We will first explain how to do this via the graphical user interface and then show you how to use the tool from your own code. First you will have to [get](Installation) Alto - simply [download](https://bitbucket.org/tclup/alto/downloads) the current version. While you are downloading the you should also obtain the [examples](https://bitbucket.org/tclup/alto/downloads/alto-examples.zip) zip-archive and unpack it in some examples folder of your choosing.

### What a Grammar Looks Like ###

Before we start parsing let us have a look at the structure of a grammar file. Specifically, we will look at an Interpreted Regular Tree Grammar (IRTG) which we use for CFG parsing. An IRTG generates trees - which are the parses we are interested in - and then turns them into outputs by applying interpretations to each node in the tree. An interpretation consists of an algebra and a mapping for each rule from tree nodes into terms in the algebra and variables.

The grammar file we will be using is elephant.irtg from the examples. Like every IRTG grammar it starts by specifying which Interpretations are used. In this case there is only one, called string:


```
#!
interpretation i: de.up.ling.irtg.algebra.StringAlgebra

```
