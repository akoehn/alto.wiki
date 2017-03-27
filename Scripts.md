There are a number of shell scripts that automate common Alto tasks. These scripts can be downloaded [here](https://bitbucket.org/tclup/alto/downloads/AltoShellScripts.zip). **In order for these scripts to work** it is necessary that an environment variable called ALTO_JAR is set to the path for a .jar file for a recent Alto version, including dependencies. These can downloaded [here](https://bitbucket.org/tclup/alto/downloads/) or [build with Maven](https://bitbucket.org/tclup/alto/wiki/Installation).

The scripts and their use can be summarized as follows:

* acc - Alto Codec Converter
    * used to convert the encoding of object in a file
    * usage is ```sh acc <inputfiles> [options]``` 
    * for each input file an output file with the same name with ".conv" appended will be created overwriting existing files
    * it is assumed that every line in the input files is either empty or encodes an instance to be converted and written into the output file
    * the **input codec** must be specified using the --input-codec/-ic option
    * the **output codec** must be specified using the --output-codec/-oc option
    * further options can be listed using the --help option
* agc - Alto