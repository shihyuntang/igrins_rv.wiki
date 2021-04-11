**Still under construction...**

* [How to install the right `gfortran` version for `Telfit`?]()
* [Why do I see error message with `ifort` while installing `Telfit`?]()
* [What is the maximum running time for igrins_rv?]()
* [How many RAM memory do I need to run igrins_rv?]()
* [How to properly cite igrins_rv?]()

***

### Q: How to install the right `gfortran` version for `Telfit`?
Answer: Install `gfortran` version 7.X.X
* On Mac: Use [Homebrew](https://brew.sh/index_ja) with `brew install gcc@7`
* On Linux: With `sudo apt install gfortran-7`

If success, `cd` to `/usr/local/bin` and check if you can see `gfortran-7` under this dir.\
Then make a symlinks for it by `ln -s gfortran-7 gfortran`.\
Finally, try `gfortran --version` to see if it is now showing version 7.X.X

--
### Q: Why do I see error message with `ifort` while installing `Telfit`?
Ans: Well... lucky you. Looks like you have `ifort` fortran complier installed already. Quickest way to resolved this is to tell `Telfit` `setup.py` not to look for `ifort`. 
1. Open the `setup.py` under `Telfit` folder, you will find two list of `compilers` and `comp_strs` around lines 188. 
2. Just delete `ifort` and `INTEL` in them.

Now you should be fine~

--
### Q: What is the maximum running time for igrins_rv?
Ans:

### Q: How many RAM memory do I need to run igrins_rv?
Ans:

#### Q: How to properly cite igrins_rv?
> Ans:



