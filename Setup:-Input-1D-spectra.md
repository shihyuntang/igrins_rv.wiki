***
To enable error estimation, ``IGRINS RV`` **cannot** get RVs from the 1D spectra reduced by [igrins plp v2.2](https://github.com/igrins/plp) from muti-exposure. **You will need the raw fits file**.

To make uncertainty estimates for the radial velocity measurements, each nodding sequence (i.e., each exposure) for an observation will have their RV calculated. In general, this is done by replacing a dark frame in-place of either the B frame (for an A extraction) or the A frame (for a B extraction) raw data, and then modify the "recipe" for the ``igrins plp v2.2`` to take these modified fits raw data in.


Download or clone the [shihyuntang/plp](https://github.com/shihyuntang/plp) to help you quickly generate all the input fits needed for ``IGRINS RV``.


***


* Running IGRINS pipeline version 2.2 (plp v2.2)\
Since we only modify the input raw fits data and the input of the recipe, making sure that the ``plp v2.2`` is able to run on your machine is the first step. See [https://github.com/igrins/plp/wiki/How-to-run-pipeline](https://github.com/igrins/plp/wiki/How-to-run-pipeline) for more detail. 


* Modify the raw data and make new recipe.
  * place your `.temp` recipe file under `./recipes/[target_name]_recipes/`. \
An example is provided: `./recipes/GJ281_recipes/20170216.recipes.tmp`

  * run plp_main_step1.py via `--> python plp_main_stepX.py [target name] [-c -h keywords]`\
This step will generate a new recipe file `20170216.recipes` with additional rows for your target like
```python
GJ 281, TAR, 1, 1, 600.000000, STELLAR_AB, 1060 2060, A B
GJ 281, TAR, 1, 1, 600.000000, STELLAR_AB, 1061 2060, B A
GJ 281, TAR, 1, 1, 600.000000, STELLAR_AB, 1062 2062, B A
GJ 281, TAR, 1, 1, 600.000000, STELLAR_AB, 1063 2062, A B
```
Additional fits file are also made with 10 & 20 in-front of the OBSIDS numbers.\
One or more `.sh` bash script are generated under `./run_sh/`, one can run them via `bash GJ281_run_igrins1.sh`.

**Note that** depends on how you setup your environment, line 10 in `./functions/run_IGRINS.py` might need to be changed.\
The default is `fh.write("source activate igr-pipe\n")`, one might need to change `source` to `conda`, or change `igr-pipe` to their environment names.

* Getting the **input** data for ``IGRINS RV``\
After seeing the `IGRINS Pipeline Finished` print out, we are ready for plp_main_step2.py\
Run step2 like step1, and you will get final spectra under `./final_A_B_spec/[target_name]`\
Move the entire folder, the `./[target_name]` under `igrins_rv/input/`, and you are ready to get RVs out from your data!



