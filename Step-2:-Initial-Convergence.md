

***
*Required if the average RV of the target star is unknown to > 5 km/s precision. Performs an abbreviated analysis of the target star observations in order to converge to coarsely accurate RVs, which will be used as starting points for the more precise analysis in the next step; simultaneously does the same for target star's vsini. Only a single echelle region is used, and all separate exposures for a given observation are combined into one higher S/N spectrum before fitting occurs.*
***

It is recommended that the user choose the most precise of the wavelength regions defined in Step 1 for Step 2. This can be specified in the `-l_use` keyword.

This code can be run on both RV standard stars and stars where RV variability is expected. The difference appears in how you specify the keywords `-g` and/or `-gX`. Note that these keywords also allow you to easily use the RV results of a previous Step 2 run as the input RV guesses for a new run.


### The terminal command
Call as:
```python
(igrins_rv) --> python main_step2.py [target name] [keywords]
```

With keywords

* -HorK : Specifies which band to process, default = K 
* -Wr : Specifies which wavelength regions file in ./Input/UseWv/WaveRegions_X to use, default is those used in methods paper (-Wr 1)
* -l_use : Specifies which single echelle order will be analyzed. Default is the first in WRegion list.
* -SN : Spectrum S/N quality cut. Spectra with median S/N below this will not be analyzed. Default = 50 
* -i : Initial vsini guess (km/s)
* -v : Range of allowed vsini variation during optimization (if set to zero vsini will be held constant), default = 5.0 km/s
* -g : Initial guess for RV (km/s) that will be uniformly applied to all nights. Use -gX instead if you want to reference an Initguesser_results file from a previous run of Step 2, which will have a different initial guess for each night. 
* -gX : The number, X, that refers to the ./*targname/Initguesser_results_X file you wish to use for initial RV guesses
* -t : Stellar template. Pick from 'synthetic' or 'livingston'. Default = 'synthetic'
* -temp : Synthetic stellar template Teff (K). See ./Engine/syn_template for all those available.
* -logg : Synthetic stellar template log(g) (cgs). See ./Engine/syn_template for all those available.
* -c : Specifies number of CPU threads to use, default is 1/2 of available ones
* -n_use : Specifies an array of nights you wish to process here (e.g. [20181111,20181112]) if you don't want to process all the nights in the ./Input/*target/ folder
* -plot : If set, will generate plots of A0 fitting results under ./Output/A0Fits/*target/fig/
* -DeBug : If set, DeBug logging will be output, as well as (lots of) extra plots under ./Temp/Debug/*target_*band/main_step1
