#### Hardware and software requirements

- **OS**: Windows, MacOS X (limited support), Linux
- **Python**: 3.8 or newer
- **RAM**: 32GB recommended
  - You can use the `--pfam24` flag to reduce the RAM usage of CoCoPyE to ~8GB, see below for more information
- **Other software prerequisites**:
  - Installation on Linux via pip/from source: gcc, make
  - Installation on MacOS without conda: [UProC](https://github.com/gobics/uproc)

#### Low-memory mode

By default, CoCoPyE uses a database based on Pfam, version 28. You can, however, decide to use Pfam 24 instead. This might lead to slightly less reliable results, but reduces the required amount of memory to ~8GB. To use Pfam 24, you need to adjust some commands.

- For the database download: `cocopye --pfam24 setup download-dependencies`
- For the testrun: `cocopye --pfam24 setup testrun`
- For a normal run: `cocopye --pfam24 run -i ... -o ... ...`

#### Installing UProC on MacOS

You need to have homebrew installed.

- Install [gcc via homebrew](https://formulae.brew.sh/formula/gcc): `brew install gcc`
- Download the UProC source: `curl -O http://uproc.gobics.de/downloads/uproc/uproc-1.2.0.tar.gz`
- Extract the source archive: `tar xvzf uproc-1.2.0.tar.gz`
- Change the directory: `cd uproc-1.2.0`
- Set the environment variable for the C compiler: `export CC=/opt/homebrew/Cellar/gcc/13.1.0/bin/gcc-13`
  - Replace the gcc version in the path by the version you installed.
- Build UProC: `./configure --enable-mmap` and then `make`

You can check if the compilation has been successful by executing `.libs/uproc-import -V`. You should get an output similar to this one:

```
libuproc version 1.2.0
zlib: 1.2.11
OpenMP: 201511
mmap: yes
```

If it works, you can then specify the path to the respective UProC-Binaries in the CoCoPyE configuration file. (The file location is printed at the start of the tool.)

#### Additional notes

- CoCoPyE has been developed on Linux with Python 3.11 and probably works best on this combination of OS and Python version. Nevertheless, we aim to support Windows, MacOS and Linux and Python 3.8+.