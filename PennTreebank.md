# Tutorial: Penn Treebank #

In this tutorial, we will:

 * convert the Penn Treebank to an Alto corpus
 * extract an IRTG for the PTB using Maximum Likelihood estimation
 * binarize this IRTG
 * bulk-parse the sentences in the PTB

## Converting the corpus ##

Alto has a specific corpus format, which other corpora must be converted into before Alto can work with them. Luckily, Alto comes with a tool for converting treebanks in the Penn Treebank format into an annotated Alto corpus. You can call it as follows:

```
$ java -cp <alto>.jar de.up.ling.irtg.script.PennTreebankConverter ..../pennTreebank/parsed/mrg/wsj/wsj.00.mrg
Processing ..../pennTreebank/parsed/mrg/wsj/wsj.00.mrg ...
Done.

Estimate IRTG weights with Maximum Likelihood on new corpus ...
Done.
```

This will read Section 00 of the WSJ corpus, and output two files. The file `out.txt` contains an annotated Alto corpus which contains  the strings and parse trees of the corpus. The file starts like this:

```
# IRTG annotated corpus file, v1.0
# 
# Converted from /Users/koller/Documents/proj/corpora/pennTreebank/parsed/mrg/wsj/wsj.00.mrg
# on Fri Jul 17 18:58:03 CEST 2015
# 
# interpretation string: class de.up.ling.irtg.algebra.WideStringAlgebra
# interpretation tree: class de.up.ling.irtg.algebra.TreeWithAritiesAlgebra

Pierre Vinken , 61 years old , will join the board as a nonexecutive director Nov. 29 .
S(NP-SBJ(NP(NNP(Pierre),NNP(Vinken)),','(','),ADJP(NP(CD('61'),NNS(years)),JJ(old)),','(',')),VP(MD(will),VP(VB(join),NP(DT(the),NN(board)),PP-CLR(IN(as),NP(DT(a),JJ(nonexecutive),NN(director))),NP-TMP(NNP('Nov.'),CD('29')))),'.'('.'))
r28(r10(r3(r1,r2),r4,r9(r7(r5,r6),r8),r4),r26(r11,r25(r12,r15(r13,r14),r21(r16,r20(r17,r18,r19)),r24(r22,r23))),r27)
```

Observe that the string and the PTB phrase-structure tree are simply two different interpretations. The corpus is called "annotated" because in addition to a string and a phrase-structure tree, each instance also contains a derivation tree (the third line). These derivation trees are with respect to the accompanying IRTG, which the corpus converter wrote into the file `out.irtg`. It begins as follows:

```
interpretation string: de.up.ling.irtg.algebra.WideStringAlgebra
interpretation tree: de.up.ling.irtg.algebra.TreeWithAritiesAlgebra

NN -> r3430 [1.6310552927744252E-4]
  [string] conc1(Esso)
  [tree] NN_1(Esso_0)

VBP -> r6860 [0.002789400278940028]
  [string] conc1(regard)
  [tree] VBP_1(regard_0)

CD -> r8047 [0.0021216407355021216]
  [string] conc1('44')
  [tree] CD_1('44_0')
```

Note that the interpretations in the grammar and the corpus have the same names and use the same algebras. See the [Algebras](Algebras) page for more information on the WideStringAlgebra and the TreeWithAritiesAlgebra.

Note also that each rule in the grammar has a weight, written in square brackets. These weights were obtained by maximum-likelihood estimation on the corpus while it was converted. They sum to one; the IRTG represents a PCFG.


## Loading and binarizing the grammar ##

You can now load `out.irtg` into the Alto GUI [as usual](GettingStarted). This opens a grammar window, like this:

![Screen Shot 2015-07-17 at 19.53.56.png](https://bitbucket.org/repo/r5rjyK/images/4190804450-Screen%20Shot%202015-07-17%20at%2019.53.56.png)

This grammar is a perfectly valid IRTG, but it has one huge disadvantage: It has rank 32 (i.e. contains rules with 32 nonterminals on the right-hand side), and the Alto parser will therefore need time O(n^33) to parse it. We need to *binarize* the grammar, i.e. bring it into a form where all rules have rank two, so we can parse it in time O(n^3).

Alto implements [a very generic algorithm for binarizing IRTGs](http://www.ling.uni-potsdam.de/~koller/showpaper.php?id=binarization-13). Briefly, this algorithm takes an IRTG and transforms it into a new, weakly equivalent IRTG that has the property that as many rules as possible are now binary. The algorithm takes as input the algebras that the new IRTG is supposed to use, plus a *regular seed* for each interpretation that says how the operations of the original algebra should be translated into operations of the new algebra.

Let's binarize the PTB grammar by selecting Tools -> Binarize. This will pop up a window like this one:

![Screen Shot 2015-07-17 at 19.58.55.png](https://bitbucket.org/repo/r5rjyK/images/2835000579-Screen%20Shot%202015-07-17%20at%2019.58.55.png)

As you can see, you need to specify for each interpretation a (binary) algebra and a regular seed. For the PTB grammar, we can use a StringAlgebra with a [StringAlgebraSeed](http://www.ling.uni-potsdam.de/tcl/alto/apidocs/index.html?de/up/ling/irtg/binarization/StringAlgebraSeed.html) for the `string` interpretation, and a BinarizingTreeWithAritiesAlgebra with a [BinarizingAlgebraSeed](http://www.ling.uni-potsdam.de/tcl/alto/apidocs/index.html?de/up/ling/irtg/binarization/BinarizingAlgebraSeed.html) for the `tree` interpretation. Once you click "Ok", a progress bar will show the progress of the binarization algorithm. When it completes, a new IRTG window will open:

![Screen Shot 2015-07-17 at 22.01.03.png](https://bitbucket.org/repo/r5rjyK/images/4277310190-Screen%20Shot%202015-07-17%20at%2022.01.03.png)

Observe that the grammar has a few more rules than the original IRTG, but all rules are at most of rank two.

If you like, you can save the binarized IRTG for future use, by selecting File -> Save IRTG:

![Screen Shot 2015-07-17 at 22.00.26.png](https://bitbucket.org/repo/r5rjyK/images/1277862605-Screen%20Shot%202015-07-17%20at%2022.00.26.png)


## Bulk parsing the WSJ corpus ##

You can now parse individual sentences using Tools -> Parse as usual:

![Screen Shot 2015-07-18 at 07.40.05.png](https://bitbucket.org/repo/r5rjyK/images/3338285523-Screen%20Shot%202015-07-18%20at%2007.40.05.png)

![Screen Shot 2015-07-18 at 07.40.13.png](https://bitbucket.org/repo/r5rjyK/images/681074143-Screen%20Shot%202015-07-18%20at%2007.40.13.png)

![Screen Shot 2015-07-18 at 07.40.44.png](https://bitbucket.org/repo/r5rjyK/images/3541308709-Screen%20Shot%202015-07-18%20at%2007.40.44.png)

You can also parse an entire corpus in [bulk](https://bitbucket.org/tclup/alto/wiki/Parsing). TBD: Write this.