# Using the graphical user interface #

We will assume that you have a copy of the irtg-<VersionNumber>-SNAPSHOT-jar-with-dependencies.jar already on your computer. if you do not have this .jar, then please visit the [installation](Installation) page. Use your shell to execute:


```
#!shell
java -jar <FolderContainingJar>/irtg-<VersionNumber>-SNAPSHOT-jar-with-dependencies.jar

```

This should bring up the graphical user interface, which is described in more detail [here](GUI).

# Using the interactive IRTG tool #

We will assume that you have a copy of the irtg-<VersionNumber>-SNAPSHOT-jar-with-dependencies.jar already on your computer. if you do not have this .jar, then please visit the [installation](Installation) page. Use your shell to execute:


```
#!shell

scala -cp jarLocation -Yrepl-sync -i init.scala
```

This should start the [shell tool](Shell).


# Using the IRTG tool in your code #