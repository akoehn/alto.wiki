# Working with Grammars in the Graphical User Interface #

![grammarWindow.png](https://bitbucket.org/repo/ny94Mo/images/4085561963-grammarWindow.png)

The grammar window gives a tabular summary of an IRTG. Each row gives a grammar rule. The first column gives the state for which a rules applies. The third column gives the label that the rule introduces, followed by the the child states in brackets if there are any. After that the fourth column gives the real weight of the rule. All the following columns give the different interpretations of the label that is used in the rule.

## File ##

The file dialogue offers all the options that are present in the main [GUI window](GUI). In addition it is possible to the tree automaton the IRTG is based on or the whole IRTG via the file dialogue. When saving a tree automaton, we recommend using the file extension '.auto' so the tool will recognize the format. When saving the IRTG for later use, we recommend using the file extension '.irtg'.

## Tools ##

![irtgToolsSmall.png](https://bitbucket.org/repo/r5rjyK/images/2203995104-irtgToolsSmall.png)

The tools dialogue option 'Show Language' brings up the [Language Window](LanguageWindow) for the the IRTG. The 'Parse' option brings up the following window:

![parseWindow.png](https://bitbucket.org/repo/r5rjyK/images/2933765846-parseWindow.png)

In this window you can type in inputs for which the IRTG has an interpretation. Type in the inputs desired and ALTO will attempt to find a rule tree from the underlying tree automaton that is mapped by the interpretations to the specified inputs. The tool then opens a [Tree Automaton Window](TreeAutomatonWindow). Where the given tree automaton generates all the rule trees that fit the requirements.