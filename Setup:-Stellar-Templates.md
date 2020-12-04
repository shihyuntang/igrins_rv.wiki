
***
*``IGRINS RV`` comes with a handful of synthetic stellar templates, but the user may wish to supply their own.*
***

Details on how the supplied templates were constructed, as well as how mismatches in Teff and log(g) between template and star affect RVs, are given in the paper. The following templates come with the package:

| Band | Teff (K)  | log(g) (cgs) |
| ---- | ------------- | ------------- |
| H | 4000  | 4.5 |
| H | 5000  | 4.5 |
| H | 6200  | 4.5 |
| H | 6400  | 4.5 |
| K | 3600  | 4.0 |
| K | 3600  | 4.5 |
| K | 3700  | 4.5 |
| K | 3900  | 4.5 |
| K | 4000  | 3.5 |
| K | 4000  | 4.5 |
| K | 4400  | 4.5 |
| K | 5000  | 4.5 |

These can generally be applied to stars of the same log(g) and a Teff within a few hundred K of the template. 

If you would like to supply your own template, the filename must follow the convention ``syntheticstellar_[band]band_T[temp]_logg[logg].txt``, the file must be placed in ``./Engine/syn_template/`` , and the file itself must follow the format:

```python
 #      wave           flux
       19380.000      0.99825212
       19380.036      0.99824445
       19380.073      0.99823262
```

with the same first line listed here, followed by the (vaccuum) wavelength in angstroms and the normalized flux. There should be no trailing blank lines at the end of the file.

> !!Note that the synthetic spectra needed to be flattened before putting into use!!
