This page provides a full overview of CoCoPyEs command line arguments and configuration options. It is primarily intended as a documentation. See the other pages in this wiki for tutorials and step-by-step instructions.

### Command Line Arguments

CoCoPyE has several subcommands. `run` is the most basic one that you will use when you want to predict completeness and contamination estimates. `toolbox` is a collection of tools to manage the CoCoPyE installation itself. `web` provides a small webserver (the one that we offer at [cocopye.uni-goettingen.de](htps://cocopye.uni-goettingen.de)). `database` can be used to create a new CoCoPyE database.

You can also call `-h`/`--help` on the main command and every subcommand for a short description of all arguments.

#### General arguments

These flags affect the whole application and have to be applied before the subcommand (e.g. `cocopye --pfam24 run ...`, not `cocopye run --pfam24 ...`.

- `--pfam24`: By default, CoCoPyE uses a database based on Pfam version 28. You can use this flag to switch to version 24. The results may be slightly less accurate *(needs verification)*, but the application will use less memory (with `--pfam24` you should be able to run CoCoPyE on systems with as little as 8GB RAM).
- `--offline`: On startup CoCoPyE contacts the database GitHub repository to check if there are any updates available. If you want to prevent this (e.g. for privacy reasons or because you don't have an internet connection anyway), you can use this flag. In general CoCoPyE shouldn't open any network connections if `--offline` is set.

#### `cocopye run`

- `-i`/`--infolder <some_path>`: Input folder containing sequences/metagenomic bins in FASTA format.
- `-o`/`--outfile <file_name.csv>`: Name of the result file (which will be created by CoCoPyE). See [[Output]] for information about the outfiles format.
- `--file-extensions <ext>`: A comma-separated list of file extensions for the input FASTA files (without the leading dot). All files in the input folder that don't have one of these extensions will be ignored. Optional parameter. Default: `fasta,fna,fa`.
- `-t`/`--threads <num_threads>`: Maximal number of threads to use. Optional parameter. Default: `8`. Please note that there seems to be a bug in UProC which leads to the thread parameter being ignored on some systems. Therefore we cannot guarantee that UProC (und therefore CoCoPyE) will respect this parameter.
- `-v`/`--verbosity`: Output verbosity. Optional parameter. Default: `standard`. See [[Output]] for more information.

#### `cocopye setup`

`cocopye setup` uses subcommands (or sub-subcommands, depending on the point of view) instead of arguments.

- `download-dependencies`: Download missing dependencies (UProC and databases). They will be saved to some standard location (`/home/<username>/.local/share/cocopye` on Linux). Usually you only need this once after you installed CoCoPyE.
- `testrun`: Run CoCoPyE with some test data from the database. You can use this command to test whether your installation works as intended. The results won't be saved. 
- `update-database`: Download the newest version of the CoCoPyE database.
- `cleanup`: Remove all files that were downloaded by `download-dependencies` (and optionally the configuration file). You can use this to delete the databases if you want to uninstall CoCoPyE.

#### `cocoype web`

`cocopye web` is completely configured via configuration file and doesn't take any arguments (except `h`/`--help`).

#### `cocopye database`

See [cocopye-database](https://github.com/gobics/cocopye-database) for more information about this subcommand.

- `-i`/`--infolder <some_path>`: Input folder containing the sequences that you want to use as references for your database
- `-m`/`--metadata <some_file.csv>`: Sequences metadata
- `-o`/`--outfolder <some_path>`: Folder with output files. This will be created by CoCoPyE.
- `-t`/`--threads <num_threads>`: Maximal number of threads to use. Optional parameter. Default: 8. Please note that there seems to be a bug in UProC which leads to the thread parameter being ignored on some systems. Therefore we cannot guarantee that UProC (und therefore CoCoPyE) will respect this parameter.

### Configuration file

CoCoPyE uses a configuration file for some settings. A default file is created on first run in the default config directory of the OS (`~/.config/cocopye/cocopye.toml` on Linux). CoCoPyE looks for a cocopye.toml in the following locations (in this order):
- the directory specified by the environment variable `COCOPYE_CONFIG` (if the variable is set)
- the current working directory
- the default config directory

Default configuration (including explanatory comments):

```toml
# These are paths to external dependencies. They are automatically set when running 'cocopye toolbox download-dependencies'.
# You can change them to point to another location, for example if you have downloaded them manually.
[external]
# Path to uproc-prot binary
uproc_prot_bin = "uproc-prot"
# Path to uproc-import binary
uproc_import_bin = "uproc-import"
# Path to uproc-orf binary
uproc_orf_bin = "uproc-orf"
# Path to UProC Pfam databases (the ones created by uproc-import). CoCoPyE expects two subdirectories at the specified path, '24' and '28'.
# They should contain the database of the respective version.
uproc_pfam_db = "none"
# Path to UProC model
uproc_models = "none"
# Path to CoCoPyE database. See https://github.com/gobics/cocopye-database for more information about its contents.
cocopye_db = "none"


# These are advanced features of CoCoPyE which are most likely not required during normal use.
# To avoid confusion they are disabled by default. You need to enable them here to be able to use the respective subcommands.
# You can find more information about these features in the CoCoPyE wiki (https://github.com/gobics/cocopye/wiki).
[advanced]
# Enable database subcommand.
enable_db_creator = false
# Enable web subcommand.
enable_webserver = false


# These are settings for the webserver provided by 'cocopye web'.
[server]
# Public URL of the website. I think we don't use it anymore. (Note to myself: Remove this in a future update.)
public_url = "localhost:8000"
# Logfile directory.
logdir = "cocopye_server_logs"
# Temporary direcory to store uploaded files.
tmpdir = "cocopye_server_tmpdir"
# Server host
host = "127.0.0.1"
# Server port
port = 8000
# Number of workers
workers = 4
# Enable/Disable debug mode. Increases the information written to stdout if activated.
debug = false


# These are settings for the Celery queue used by the webserver.
[server.celery]
# Due to some strange problem it is currently not possible to change these options (backend and broker).
# Looks like you're stuck with redis on localhost. Sorry. I will try to fix it in the future.
backend = "redis://localhost"
broker = "redis://localhost"
# Number of Celery workers. If there are more requests than available workers they have to wait in the
# queue until a worker is available.
workers = 4
# Time limit for a CoCoPyE task. If the time limit is exceeded the task will be aborted.
# Use 0 to disable the limit.
time_limit = 0
```