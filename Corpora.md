This section will explain some core concepts related to corpora. There are two types of corpora. Unannotated corpora and annotated corpora.

## Unannotated Corpora ##

Unannotated corpora which take the following form:

```
/// IRTG unannotated corpus file, v1.0
///
/// Alto Lab corpus #2: PTB Section 00, <= 100 characters
/// (exported on 2017-03-31 11:47:04)
///
/// interpretation i: class de.up.ling.irtg.algebra.StringAlgebra

the woman watches the woman
```

"///" indicates a comment (the sequence used for comments is the sequence of characters used in first sequence of non-whitespace character in the first line). In the first line the comment must always be followed by "IRTG unannotated corpus file, v1.0". Before the corpus begins it is necessary to declare all the interpretations which occur in a corpus with lines of the form ``` interpretation i: class de.up.ling.irtg.algebra.StringAlgebra ``` A corpus can declare an arbitrary number of interpretations. Observations must be separated by an empty line and each non-empty line declares an object that is part of an observation tuple. Each tuple must contain exactly as many objects as there are interpretations. The n-th object will be interpreted (and parsed) as an object from the n-th interpretation.

A corpus is only meaningful when it is opened with an IRTG, which can be used to parse observations.

## Annotated Corpora ##

An annotated corpus takes the form:

```
/// IRTG annotated corpus file, v1.0
///
/// Alto Lab corpus #2: PTB Section 00, <= 100 characters
/// (exported on 2017-03-31 17:32:50)
///
/// interpretation string: class de.up.ling.irtg.algebra.WideStringAlgebra
/// interpretation tree: class de.up.ling.irtg.algebra.TreeWithAritiesAlgebra

Pierre Vinken , 61 years old , will join the board as a nonexecutive director Nov. 29 .
S(NP-SBJ(NP(NNP(Pierre),NNP(Vinken)),','(','),ADJP(NP(CD('61'),NNS(years)),JJ(old)),','(',')),VP(MD(will),VP(VB(join),NP(DT(the),NN(board)),PP-CLR(IN(as),NP(DT(a),JJ(nonexecutive),NN(director))),NP-TMP(NNP('Nov.'),CD('29')))),'.'('.'))
r28(r10(r3(r1,r2),r4,r9(r7(r5,r6),r8),r4),r26(r11,r25(r12,r15(r13,r14),r21(r16,r20(r17,r18,r19)),r24(r22,r23))),r27)
```
The first line must always contain ``` IRTG annotated corpus file, v1.0 ```. Every instance needs to end with a derivation tree which is taken from the IRTG it is associated with. This is taken to be the "correct" analysis for the input.