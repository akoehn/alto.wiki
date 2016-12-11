# Connecting to Alto Lab

You can record runtimes and accuracies in Alto Lab. Use the bash script in `scripts/alab` for this.

## Configuration

`alab` caches grammars and corpora that it downloads from Alto Lab in the directory `~/.alto`. It requires a configuration file at `~/.alto/alto.cfg`, which specifies how to connect to Alto Lab. A minimal configuration file looks as follows:

```
altolab.baseurl=http://bla.com:5000/
altolab.username=uuuuuu
altolab.password=pppppp
```

Use the same username and password that you would use to login on the Alto Lab website.

