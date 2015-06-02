# A quick tutorial on semantic parsing with graphs #

First, download the ZIP distribution of Aida and unpack it.

You can then start Aida in its GUI mode as follows (replace the version number as needed):

```
java -jar target/irtg-1.1-SNAPSHOT-jar-with-dependencies.jar
```

This will open a window that looks as follows. Note that on Windows and Linux, the window contains a menu bar with entries "File", "Tools", and "Window"; on MacOS, these entries are in the system menu bar at the top of the screen.

![Screen Shot 2015-05-27 at 16.16.40.png](https://bitbucket.org/repo/ny94Mo/images/2874820046-Screen%20Shot%202015-05-27%20at%2016.16.40.png)

Next, load an example grammar that can map between strings and graphs. For instance, the grammar "hrg.irtg" comes in the examples subdirectory of the Zip file you downloaded. Go to File -> Load IRTG and select the grammar file. This should open a window that looks as follows:

![Screen Shot 2015-05-27 at 16.18.42.png](https://bitbucket.org/repo/ny94Mo/images/1617309522-Screen%20Shot%202015-05-27%20at%2016.18.42.png)

The first four columns specify a weighted regular tree grammar (RTG) describing the grammatically correct derivation trees. The fifth and sixth column specify the homomorphisms into the string and graph algebra. Note the similarity between this grammar and the one in Fig. 5 of [Koller, IWCS 2015](http://www.ling.uni-potsdam.de/~koller/papers/irtg-sgraph-15.pdf).

You can now parse a sentence and have it translated into a graph by selecting Tools -> Parse and typing a sentence in the "string" field. Try, for instance, the string "the boy wants to go". This will open a parse chart window, which looks like this:

![Screen Shot 2015-05-27 at 16.21.50.png](https://bitbucket.org/repo/ny94Mo/images/4108279631-Screen%20Shot%202015-05-27%20at%2016.21.50.png)

The parse chart is another weighted RTG which describes only those derivation trees that are grammatically correct and also consistent with your input. You can look at these derivation trees by selecting Tools -> Show Language. In the language window which opens up, select View -> Add View twice so you can look at the string interpretation and the graph interpretation along with the derivation tree. The result should look like this:

![Screen Shot 2015-05-27 at 16.23.49.png](https://bitbucket.org/repo/ny94Mo/images/1198790576-Screen%20Shot%202015-05-27%20at%2016.23.49.png)

This tells you that your sentence had a single derivation with this grammar, and shows you the derivation tree, the terms over the string and the graph algebra to which the homomorphisms map the derivation tree, and the values of these terms in the two algebras. Note in particular that control behavior of "wants" is represented correctly, in that the "boy" node is the ARG0 of two different predicates.

## Where to go from here? ##

You are now ready to write your own IRTGs. Have a look at hrg.irtg (it's a text file) to familiarize yourself with the syntax. Notice that each RTG rule, say `A -> f(B,C)`, comes with single terminal symbol `f`, and that no two rules use the same terminal symbol. The lines just below which start with `[string]` and `[graph]` specify the value of `f` under the two homomorphisms. The symbol `*` in the string interpretation means string concatenation. The symbols `r_xxx`, `f_xxx`, and `merge` evaluate to rename, forget, and merge operations of the s-graph algebra, respectively. Constants in the graph algebra must be enclosed in quotes, and their syntax roughly follows the syntax for AMR graphs. Annotations in angle brackets, such as `<root>`, after a node u indicate that u is a source node (in this case, a root-source).

Please get in touch with me on Piazza if you run into problems of any kind.
