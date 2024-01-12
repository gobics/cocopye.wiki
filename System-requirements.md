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

TODO

#### Additional notes

- CoCoPyE has been developed on Linux with Python 3.11 and probably works best on this combination of OS and Python version. Nevertheless, we aim to support Windows, MacOS and Linux and Python 3.8+.