# Outputs

## Step1

The telluric fitting results using the `Telfit` package are saved to "./Output/[target_name]_[band]/A0Fits". The best fitted telluric spectra are save as\\
**[NIGHT]A0_[A/B nodding]treated_[band].fits**

Visualization of the fitting result can be find under "./Output/[target_name]_[band]/A0Fits/figs_K". Where users will mostly (or only) need the **A0Telfit_OrderXX_[NIGHT]_[A/B nodding].png**, which show the final fitting result.

## Step2


## Step3
### --Data--
Output files are saved to "./Output/[target_name]_[band]/RV_results_[run_number]". The primary output is the **RVresultsSummary.fits** file, which contains the following columns in its table:
* 'NIGHT' : Designation of observation based on PrepData files, either in format YYYYMMDD or YYYYMMDD_XXXX, where XXXX is for Multi-RVs per Night mode (see Setup: PrepData Files page)
* 'JD' : Julian date
* 'RVfinal' - Final RV estimate for each 'NIGHT'
* 'STDfinal' - Final uncertainty estimates of RVs

This is likely all you are looking for. If any of your observations were taken during the time when IGRINS experienced the defocus, IGRINS RV also automatically outputs this main summary file subdivided into the observations taken during the defocus (**RVresultsSummary_Defocus.fits**) and otherwise (**RVresultsSummary_Focus.fits**). The same goes for the summary plots.

### --Data-- (Advanced)

In the RVresultsSummary files, there is also the column: 

* 'Sigma_method2' - The variance in IGRINS RV's estimation method for each wavelength region. This can be ignored, with one exception. If you are using a different means of generating stellar template than those provided, or have defined your own wavelength regions for analysis, then it is recommended that you apply your version of the pipeline to an RV standard star in order to characterize these variances under the new conditions. In this case, you would run Step 3 in STD mode on an RV standard, and take the output 'Sigma_method2' array and plug it back into IGRINS RV under ./Engine/classes.py. Your uncertainties would then be properly characterized when you run science targets with the new setup.

There are additional columns present as well, but these should not be needed by the user:
* 'RVBOX' - 2D array of the RV estimates from different orders for each 'NIGHT'
* 'STDBOX' - 2D array of the uncertainty estimates in the RVs from different orders for each 'NIGHT', without method uncertainty added in
* 'Sigma_ON2'- 2D array of the variance estimates in the RVs from different orders for each 'NIGHT', with method uncertainty added in

If Step 3 was run in STD mode, there will also be:
* 'Sigma_O2' - The variance of RVs within a given order across all exposures
* 'Sigma_ABbar2' - 2D array of the median  of the variances of each set of  observations

There will also be RVresultsRawBox.fits, which provides the results of the spectral model fits without any additional processing. Users should not need this.


### --Plots--
Plots of individual spectral fits will be under "./Output/[target_name]_[band]/figs/main_step3_[band]_[run_number]". The plots titled
* "parfit" is the full spectral fit to the data
* "parfitS" shows solely the stellar template contribution
* "parfitT" shows solely the telluric template contribution

