**Still under construction...**

* [How to install the right `gfortran` version for `Telfit`?]()
* [Why do I see error message with `ifort` while installing `Telfit`?]()
* [What is the typical run time of `IGRINS RV`?]()
* [How many RAM memory do I need to run `IGRINS RV`?]()
* [How to properly cite `IGRINS RV`?]()

***

### Q: How to install the right `gfortran` version for `Telfit`?
**Answer:** Install `gfortran` version 7.X.X
* On Mac: Use [Homebrew](https://brew.sh/index_ja) with `brew install gcc@7`
* On Linux: With `sudo apt install gfortran-7`

If success, `cd` to `/usr/local/bin` and check if you can see `gfortran-7` under this dir.\
Then make a symlinks for it by `ln -s gfortran-7 gfortran`.\
Finally, try `gfortran --version` to see if it is now showing version 7.X.X

--
### Q: Why do I see error message with `ifort` while installing `Telfit`?
**Answer:** Well... lucky you. Looks like you have `ifort` fortran complier installed already. Quickest way to resolved this is to tell `Telfit` `setup.py` not to look for `ifort`. 
1. Open the `setup.py` under `Telfit` folder, you will find two list of `compilers` and `comp_strs` around lines 188. 
2. Just delete `ifort` and `INTEL` in them.

Now you should be fine~

--
### Q: What is the typical run time of `IGRINS RV`?
**Answer:** This really depends on the setup of your machine. With an Intel Core i9-9980XE CPU (18 cores/36 threads) running GJ281 K band on 64 nights and 4 orders, it took about 6.6 hours for Step 1 (Telluric Modelling) and about 1.2 hours for Step 3 (Analysis) to finish. As for the H band, the runtime will be about 1.5 times longer for having more orders to process.

--
### Q: How many RAM memory do I need to run `IGRINS RV`?
**Answer:**

--
### Q: How to properly cite `IGRINS RV`?
**Answer:** Please cite the arXiv version of this work on [Stahl et al. 2021 arXiv](https://ui.adsabs.harvard.edu/abs/2021arXiv210402082S/abstract) for now. The former citation will be updated after it is available.

BibTex:
```
@ARTICLE{2021arXiv210402082S,
       author = {{Stahl}, Asa G. and {Tang}, Shih-Yun and {Johns-Krull}, Christopher M. and {Prato}, L. and {Llama}, Joe and {Mace}, Gregory N. and {Lee}, Jae Joon and {Oh}, Heeyoung and {Luna}, Jessica and {Jaffe}, Daniel T.},
        title = "{IGRINS RV: A Precision RV Pipeline for IGRINS Using Modified Forward Modeling in the Near-Infrared}",
      journal = {arXiv e-prints},
     keywords = {Astrophysics - Instrumentation and Methods for Astrophysics},
         year = 2021,
        month = apr,
          eid = {arXiv:2104.02082},
        pages = {arXiv:2104.02082},
archivePrefix = {arXiv},
       eprint = {2104.02082},
 primaryClass = {astro-ph.IM},
       adsurl = {https://ui.adsabs.harvard.edu/abs/2021arXiv210402082S},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}
```



