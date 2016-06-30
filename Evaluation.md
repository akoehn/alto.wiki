Alto's performance can be evaluated with the integrated 'laboratory', which interacts with a database.

# Database structure #

yet to come...

# Creating a new task #

To create a new task, create a new row in the 'task' table of the database. The ID is chosen automatically, as a name you can choose any that describes the task well. Next, reference the grammar and corpus you want to use in this task by their ID in the respective database tables. You can add new grammars and corpora to the potsdam database [here](http://tcl.ling.uni-potsdam.de:5000).

Next comes the actual task, in the (misnamed) row 'tree', which is executed for every instance in the corpus. In each line, you compute a new object, the syntax is 'object = value'. For the value, you can use

1. previously defined variables,
1. the '$' symbol for the main grammar (as an InterpretedTreeAutomaton object),
1. <abc> for the input object given by the current corpus instance's interpretation abc. (where eg abc=graph)
1. Strings in quotation marks, numbers e.g. in the format 0.001 (no quotationmarks)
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

# Running a task #
To run a task, first create a file 'database.data' with the connection data of your database, in the exact format (no whitespace)

```
#!custom
serverName=abc
userName=abc
password=abc
port=abc (usually 3306)
dbName=abc
```

in the folder where you want to run the next command-line step. You can then run

```
#!custom
java -cp PATH_TO_ALTO_JAR de.up.ling.irtg.laboratory.CommandLineInterface -taskID XY
```

where XY refers to the ID in of the task you want to run, in the database. For help on further options, run the command without the -taskID option, or with the -h option (check this out, they are helpful).

The results are automatically entered into the database, and for the potsdam database can be viewed [here](http://tcl.ling.uni-potsdam.de:5000).

# Additional data #

Sometimes you want to use larger strings as a parameter in your task, e.g. when you want to use the same task for different grammars, and do not want to create a new task entry in the database every time. You can do that by adding entries to the additional_data table of the database. When running the task, add the -data x y ... option, where x y etc. are the ID's of the entries in the additional_data table. In the task definition, the data is refered to with \#0, \#1 etc, in the order their ID's are mentioned in the '-data' option.

Example: When a task with the code

```
#!custom
var1 = #1
var2 = #0
```

is run with the command-line option ```-data 25 7```, then var1 gets the string entered in the additional_data table with ID 7, and var2 the one with ID 25.
