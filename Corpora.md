This section will explain some core concepts related to corpora. There are two types of corpora. The first type are unannotated corpora which take the following form:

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