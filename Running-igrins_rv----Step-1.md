

***

**Step 1 - Telluric Modelling**

_Defines the wavelength regions to be analyzed; generates a synthetic, high-resolution telluric template for use in later model fits on a night by night basis._

***
# Defining analysis regions
By default, IGRINS RV analyzes portions of 5 echelle orders in the H band and 4 in the K band. These regions were handpicked based off visual inspections of preliminary fits to target star spectra.


After a spectrum is fit, the telluric template power (see Section \ref{ssec:model}) can be set to zero to give the best fit stellar contribution, and vice versa. This provides a straightforward means of distinguishing the telluric and stellar content of a given order. Each order's suitability for providing precise RV measurements can then be judged by the extent of its telluric and stellar absorption. 

We require each analysis region to have significant, well-spaced telluric and stellar absorption lines. The presence of adequate telluric absorption is necessary for an accurate wavelength solution, and leaves only 10 eligible orders in each of the H and K bands; of these, only 6 in the K band and 6 in the the H band host significant stellar lines.

Beyond these requirements, we also only select regions away from the edge of the detector (typically at least 150 pixels distant) to avoid fitting issues due to the blaze dominating absorption lines. We choose regions that are bookended by telluric absorption as much as possible, as this helps ground the cubic wavelength solution. Lastly, our visual inspections ensure no regions are included where the stellar template is a poor fit to the data, such as when an absorption line is present in observation that is not in the line list of a stellar model.

We select our K band wavelength regions by inspection of fits to both GJ 281 and V830 Tau spectra. By using two stars with different RVs, observed at different airmasses, and with drastically different \vsini ($\sim$ 2.5 \kms versus $\sim$ 30.5 \kms), we ensure our selection is robust to a range of target star and atmospheric properties. We do the same with the H band wavelength, using HD 26257 and Tau Boo A for the diagnostic fits. The associated plots for GJ281 and HD 26257 are displayed in Figures \ref{fig:GJ281_1}-\ref{fig:GJ281_2} and \ref{fig:HD26257_1}-\ref{fig:HD26257_2}, respectively.

Some regions selected through this method ultimately performed poorly in our RV standard star analysis (typically because they covered less overall wavelength space than others, see Section \ref{sec:results} for more details). Thus our final analysis regions (Table \ref{tab:waves}) number only 4 in the K band and 5 in the H band.

Call as:
```python
(igrins_rv) --> python main_step0.py [target name]
```

With keywords

* -HorK : Specifies which band to process, default = K 
* -AM : Specifies maximum airmass difference allowed between TAR and STD (A0) stars, default = 0.25 