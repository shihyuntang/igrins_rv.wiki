
***
*Setting up and running ``IGRINS RV`` is easy if you have **Anaconda(Conda)** installed!\
NOTE:The current versions (v0.9.X) of ``IGRINS RV`` has only been tested on Linux and MacOS...*
***

## Package installation (part 1)

First, download/clone **igrins_rv** from github (and extract it) to the directory of your choice. Then `cd` to the directory. 

### Package installation with conda
You can use a single command to setup an environment with all needed packages (except ``Telfit``):
```
conda env create
```
(reading the **environment.yml** file, and install all the package listed inside)

This will create an environment called ``igrins_rv``. You can use
```
conda info --envs
```
to check all available environments.

Use
```
conda activate igrins_rv
```
or
```
source activate igrins_rv
```
to enter the environment.

If you are successful, your command line will look like
```
(igrins_rv) -->
```

### Manual package installation
If you do not have **Conda**, the basic requirement for running ``IGRINS RV`` 
is with python.3.7 or later, and following packages/versions:
* python=3.7
* matplotlib=3.1.3
* numpy=1.18.1
* pandas=1.0.3
* scipy=1.4.1
* astropy=4.0
* multiprocess
* cython=0.29.15
* requests=2.23.0
* nlopt=2.6.1
* via pip: pysynphot=0.9.14



***

## Packages installation (part 2) - ``Telfit``

``IGRINS RV`` comes with the files for ``Telfit``, but they need to be installed.\
Note that the original `Telfit` package is available on https://github.com/kgullikson88/Telluric-Fitter, but the files that come with ``IGRINS RV`` are modified, such that one line in ``./src/TelluricFitter.py`` is different:
```python
line 672: resolution=None, vac2air=self.air_wave) 
```
becomes:
```python
line 672: resolution=None, vac2air=False) 
```

**To install ``Telfit``:**\
First, check your machine's **gfortran** version with
```
gfortran --version
```
Currently, ``Telfit`` cannot not work under versions < v9.X.X. We are not sure about v8.X.X, but v5.5.0 & v7.5.0 have been tested and work fine.

Also, ``Telfit`` only recognizes "gcc" & "gfortran", so please make sure the installed gcc is callable by 
```
gfortran
```
(See this [FAQ section](https://github.com/shihyuntang/igrins_rv/wiki/FAQ#q-how-to-install-the-right-gfortran-version-for-telfit) if you do not know how to install the proper gfortran version and make symlinks for `gfortran`).

If you intend to use more the 6 threads to run this pipeline, we recommend you go to Telfit's `setup.py`, and modify 
```python
line 60: num_rundirs = 4
```
to a number that is **THREE** times the threads you intend to use.

Now, enter the `igrins_rv` environment (within which Telfit must be installed) and `cd` into `Telluric-Fitter-master`, then run
```
(igrins_rv) --> python setup.py build
(igrins_rv) --> python setup.py install
```

```diff
---KNOWN BUG DURING ``TelFit`` INSTALLATION ---
```

If you see error like:
```
  File "setup.py", line 223, in MakeLBLRTM
    subprocess.check_call(["make", "-f", "make_lblrtm", make_str], cwd="{}lblrtm/build".format(TELLURICMODELING))
  File "/usr/lib/python2.7/subprocess.py", line 541, in check_call
    raise CalledProcessError(retcode, cmd)
subprocess.CalledProcessError: Command '['make', '-f', 'make_lblrtm', 'linuxGNUsgl']' returned non-zero exit status 2
```
during the installation, don't panic! This is a well know issue and been discussed on https://github.com/kgullikson88/Telluric-Fitter/issues/15.\
The work around for this are:
1. Open `~/.TelFit/lblrtm/src/lblatm.f90`, and at line 7555 position 31. Change 
```
IF (RANGEI .LT. DR) STOP'STOPPED IN FNDPTH' 
--> IF (RANGEI .LT. DR) STOP 'STOPPED IN FNDPTH'
```
A missing **space** between *STOP* and *'STOPPED'*.

2. Open `Telluric-Fitter-master/setup.py` and commented out line 211, 
```
#subprocess.check_call(["tar", "-xzf", '{}{}'.format(TELLURICMODELING, fname), '-C', TELLURICMODELING])
```
This line will unzip again the problematic file that we just fix in (1), so remove/commented it out.

3. Rerun 
```
(igrins_rv) --> python setup.py build
(igrins_rv) --> python setup.py install
```

Then, you can use
```
conda list
```
to check if `Telfit` installed successfully.


***
## Packages installation (part 3) - ``igrins plp``

> If you are only testing the function of `IGRINS RV`, you can skip steps related to `plp`, and go to the [Demo for IGRINS RV](https://github.com/shihyuntang/igrins_rv/wiki/Demo-with-Example-Data-(GJ281)#demo-for-igrins-rv) section under the [Demo with Example Data (GJ281)](https://github.com/shihyuntang/igrins_rv/wiki/Demo-with-Example-Data-(GJ281)). 

To enable error estimation, ``IGRINS RV`` cannot get RVs from the 1D spectra reduced by ``igrins plp v2.2.0`` from muti-exposure. Thus, one will alway need to re-run ``igrins plp`` to get separated A and B frame 1D spectra.
Download or clone ``igrins plp v2.2.0`` at [https://github.com/shihyuntang/plp](https://github.com/shihyuntang/plp).
See [Setup: Input 1D spectra (plp)](https://github.com/shihyuntang/igrins_rv/wiki/Setup:-Input-1D-spectra-(plp)) for more detail.

> If you already have ``igrins plp v2.2.0`` on your machine, you can just download `plp_main_step1.py`, `plp_main_step2.py`, and `plp_main_step2_s.py`. Put these three `.py` files at the same level as the `igr_pipe.py`.

