**I get an error when I try to install CoCoPyE using Python 3.12.**

> CoCoPyE depends on numba, which doesn't support Python 3.12 yet. The installation should work once this is resolved. There is an [issue](https://github.com/numba/numba/issues/9197) that tracks the progress. Meanwhile, you can use Python 3.8-3.11 (for example by creating a conda environment with `conda create -n cocopye python=3.11`).

**The Pfam database import takes forever on Windows.**
> This is a known problem. *TODO: ...*

**I have missing symbols when using the Windows command line.**
> ...