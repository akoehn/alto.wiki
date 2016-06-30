Alto's performance can be evaluated with the integrated 'laboratory', which interacts with a database.

# Database structure #

yet to come...

# Creating a new task #

To create a new task, create a new row in the 'task' table of the database. The ID is chosen automatically, as a name you can choose any that describes the task well. Next, reference the grammar and corpus you want to use in this task by their ID in the respective database tables. You can add new grammars and corpora to the database [here](http://tcl.ling.uni-potsdam.de:5000).

Next comes the actual task, in the (misnamed) row 'tree', which is executed for every instance in the corpus. In each line, you compute a new object, the syntax is 'object = value'. For the value, you can use

1. previously defined variables,
1. the '$' symbol for the main grammar (as an InterpretedTreeAutomaton object),
1. <abc> for the input object given by the current corpus instance's interpretation abc. (where eg abc=graph)
1. functions that are annotated with '@OperationAnnotation(code="xyz")' in the Alto source code (you refer to them with xyz). Constructors and static functions do not need a reference to the class they belong to, their 'code'-annotation must be unique within the whole Alto project. Non-static functions are called with a '.', as in '$.filter("graph", <graph>)', see example below;
1. as a shortcut, $.[abc] refers to the interpretation abc of the grammar $ (also works for other IRTG variables that are not '$');
1. \#0, \#1 etc to refer to additional data, see below.

Example: 


```
#!custom
filteredIRTG = $.filter("graph", <graph>)
```


referring to

```
#!java
    @OperationAnnotation(code = "filter")
    public InterpretedTreeAutomaton filterForAppearingConstants(String interpName, Object input) {
...
}
```

A line starting with 'init' or 'global' is called once per corpus, and not once per instance. 'init' is called before all the instances, 'global' after. If an assignment of a global variable uses non-global variables, it is given the array of all values obtained for each instance.
For a line starting with 'export', the value of this variable is entered as a result in the database for every run.

Additionally, you can measure times with the commands 'starttime xyz' and 'stoptime xyz' where xyz is a name of your choosing.

A full example task:

```
#!custom
starttime total
automaton = $.auto.intersect($.[graph].invhom($.[graph].alg.decomp(<graph>)))
export derivation_tree = automaton.viterbi
export result = $.[string].alg.eval($.[string].hom.apply(derivation_tree))
stoptime total
```


