# Download #

The easiest way of getting set up is to [download](https://bitbucket.org/tclup/irtg/downloads) a jar that contains all the necessary java classes to get you started. The IRTG tool requires a current (1.8) version of the [Java Runtime Environment (JRE)](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Once you have these essentials, extract the jar (if you downloaded a package) and you are ready to [get started](GettingStarted) using the tools.

# Compile from Source #

The IRTG tool can be installed using the [Apache Maven tool](https://maven.apache.org/). If you have maven installed you can then compile a version of the IRTG tool yourself in order to get the most up to date version (which also contains up date errors).

First you should clone this repository using 
```
#!shell

hg clone https://www.bitbucket.org/tclup/irtg

```

if you need help with this, visit the [Bitbucket 101](https://confluence.atlassian.com/display/BITBUCKET/Bitbucket+101).

Once you have cloned the the repository you can compile the code from the shell by changing to the cloned folder and using:


```
#!shell
mvn -Pfatjar clean install assembly:single

```

If the creation of a .jar is successful, then you should find the result under <PathToYourClone>/target/irtg-1.1-SNAPSHOT-jar-with-dependencies.jar. From this point you are ready to [get started](GettingStarted).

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