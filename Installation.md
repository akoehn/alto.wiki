# Download #

The easiest way of getting set up is to [download](https://bitbucket.org/tclup/irtg/downloads) a Jar file that contains all the necessary java classes to get you started. Throughout this documentation, we will refer to this Jar file as `<alto>.jar`. In reality, it might be called e.g. `alto-2.0.jar`.

Alto requires a current (1.8) version of the [Java Runtime Environment (JRE)](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

# Compile from Source #

Instead of downloading the Jar, you can also compile Alto from source. You need a [Mercurial](https://mercurial.selenic.com/) client and [Apache Maven](https://maven.apache.org/) to do this, in addition to the JDK 8. Be aware that if you use the cutting-edge source code, you will also get cutting-edge bugs.

First, clone the repository:
```
#!shell

hg clone https://www.bitbucket.org/tclup/irtg

```

If you need help with this, visit the [Bitbucket 101](https://confluence.atlassian.com/display/BITBUCKET/Bitbucket+101).

This creates a folder `alto` under your current working directory. Change to that folder and build Alto:

```
#!shell
mvn install

```

You will find the results in `target/alto-<version>.jar` (for just the Alto classes themselves) and `target/alto-<version>-jar-with-dependencies.jar` (for a "fat jar" that contains the Alto classes together with all libraries on which Alto depends). You can use `target/alto-<version>-jar-with-dependencies.jar` wherever we say `<alto>.jar` below; for instance, you can do

```
#!shell
java -jar target/alto-<version>-jar-with-dependencies.jar
```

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