There are a number of shell scripts that automate common Alto tasks. These scripts can be downloaded [here](https://bitbucket.org/tclup/alto/downloads/AltoShellScripts.zip). **In order for these scripts to work** it is necessary that an environment variable called ALTO_JAR is set to the path for a .jar file for a recent Alto version, including dependencies. These can downloaded [here](https://bitbucket.org/tclup/alto/downloads/) or [build with Maven](https://bitbucket.org/tclup/alto/wiki/Installation).

The scripts and their use can be summarized as follows:

* acc - Alto Codec Converter
    * used to convert the encoding of object in a file
    * usage is ```sh acc <inputfiles> [options]``` input file 
* agc - Alto