

***

# **Step 0 - Setup**

_Collects and organizes the available data for the target spectra and their associated telluric (A0) standards._

***

### Creating a PrepData File

If the user's target observations occurred before April 1, 2019, Step 0 will automatically consult a master observing log file to retrieve the relevant information on filenames, coordinates, observing times, and conditions. It will then output the information to a PrepData file under ./Input/PrepData.

Step 0 can also split up nights into different observations as needed by user...somehow...

However, if the the observations occurred after this date, a more recent observing log file must be uploaded for Step 0 to run, or, the output files it generates must be compiled by the user themselves. 

Each target star results in two PrepData files. PrepData_targ_[target name].txt contains the relevant information on the target star observations themselves. An example:

```python
night beam tag mjd facility airmass bvc
20141123 A 0142 2456986.0135894674 McDonald 1.2989 22.851453
20141123 B 0143 2456986.0150596066 McDonald 1.3051 22.848429
20170128 A 0073 2457782.8031455 DCT 1.21 -6.2837688
20170128 B 0074 2457782.804542 DCT 1.21 -6.2871552
20170216 A 0060 2457801.6938664997 DCT 1.2 -14.780613
20170216 B 0061 2457801.7016185 DCT 1.19 -14.801859
```

PrepData_A0_[target name].txt contains the relevant information on the associated A0 star observations. An example:

```python
night tag humid temp zd press obs airmass
20141123 0146 NOINFO NOINFO NOINFO NOINFO McD 1.3051
20170128 0056 36.0 -0.3 34.035 1031.0 DCT 1.21
20170216 NA NA NA NA NA NA NA
```

Several things ought to be noted. First, only one A0 observation corresponds to each night. "night" means something more like "observation", as it can be split up with a subscript into multiple observations taken throughout a night, each of which would be analyzed separately. For instance, the first file above could have instead looked like:

```python
night beam tag mjd facility airmass bvc
20141123_01 A 0142 2456986.0135894674 McDonald 1.2989 22.851453
20141123_01 B 0143 2456986.0145989231 McDonald 1.2994 22.850274
20141123_02 A 0144 2456986.0150596066 McDonald 1.3051 22.848429
20141123_02 B 0145 2456986.0154691237 McDonald 1.3089 22.847463
```

"tag" refers to the number of the four digit file number, "bvc" refers to the barycentric velocity **correction**, "temp" to the temperature at the observatory, "zd" to the zenith distance, and "press" to the atmospheric pressure. 

Note that for McDonald data, "NOINFO" is filled into some A0 columns because the information is not provided in the fits file headers. Such a night would still be fit by Telfit, but these parameters would be allowed to vary. However, "NA" means no A0 star was observed, and *igrins_rv* will automatically skip over such an observation and refuse to analyze it.

### The terminal command

Call as:
```python
(igrins_rv) --> python main_step0.py [target name]
```

With keywords

* -HorK : Specifies which band to process, default = K 
* -AM : Specifies maximum airmass difference allowed between TAR and STD (A0) stars, default = 0.25 