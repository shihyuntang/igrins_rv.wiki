

***

**Step 0 - Setup**

_Collects and organizes the available data for the target spectra and their associated telluric (A0) standards._

***

If the user's target observations occurred before April 1, 2019, Step 0 will automatically consult a master observing log file to retrieve the relevant information on filenames, coordinates, observing times, and conditions. If the the observations occurred after this date, a more recent observing log file must be uploaded for Step 0 to run, or, the output files it generates must be compiled by the user themselves. 

Step 0 can also split up nights into different observations as needed by user...somehow...

Call as:
```python
(igrins_rv) --> python main_step0.py [target name]
```

With keywords

* -HorK : Specifies which band to process, default = K 
* -AM : Specifies maximum airmass difference allowed between TAR and STD (A0) stars, default = 0.25 