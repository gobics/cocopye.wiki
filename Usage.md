This page provides an overview over the most important command line arguments and some example commands. For a full list of parameters, see [[this page|Configuration]].

During normal use you almost always want to use the `cocopye run` subcommand. `cocopye toolbox` is only used for maintenance tasks (e.g. installation of dependencies or updating the database). `cocopye web` and `cocopye database` are advanced commands that you most likely won't need (see their respective pages if you want more information on them).

The most basic CoCoPyE command is

```
cocopye run -i <input folder> -o <outfile>
```

The input folder has to contain the sequence/MAG files that you want to process. The outfile can be an arbitrary filename and will be created by CoCoPyE.

You can switch to Pfam version 24 by using the `--pfam24` flag. This might lead to slightly less reliable results, but can improve the performance on systems with low memory (< 16GB). Please note that this flag needs to be inserted *before* the subcommand.

```
cocopye --pfam24 run -i <input folder> -o <outfile>
```

Before each run CoCoPyE checks if there is a new database update. If you want to prevent this, you can use the `--offline` flag.

```
cocopye --offline run -i <input folder> -o <outfile>
```

You can change the number of threads that CoCoPyE uses with `-t`.

```
cocopye run -i <input folder> -o <outfile> -t <num_threads>
```

> **Warning**
> During development we have encountered a bug in UProC which leads to the number of threads provided as parameter being ignored. This bug occured on several, but not all systems. On affected systems UProC seems to use mostly either 8 or 16 threads, regardless of the parameter provided. Therefore we sadly cannot guarantee that this argument always gets respected.