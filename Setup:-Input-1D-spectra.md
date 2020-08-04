***
To enable error estimation, igrins_rv **cannot** get RVs from the 1D spectra reduced by [igrins plp v2.2](https://github.com/igrins/plp) from muti-exposure. **You will need the raw fits file**.
***

To make uncertainty estimates for the radial velocity measurements, each nodding sequence (i.e., each exposure) for an observation will have their RV calculated. In general, this is done by replacing a dark frame in-place of either the B frame (for an A extraction) or the A frame (for a B extraction) raw data, and then modify the "recipe" for the igrins plp v2.2 to take these modified fits raw data in.

