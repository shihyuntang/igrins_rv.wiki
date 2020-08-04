

***

_Collects and organizes the available data for the target spectra and their associated telluric (A0) standards._

***

### Creating PrepData Files

**If you have a copy of the IGRINS Observation MASTERLOG:** Step 0 will automatically consult the log to retrieve the relevant information on filenames, observing times, and observing conditions. It will then output the information to two PrepData files under ./Input/PrepData.

**If you DO NOT have a copy of the IGRINS Observation MASTERLOG:** You cannot run Step 0, but must make the PrepData files yourself. Details on their contents and format are given below.

Each target star run with IGRINS RV requires two PrepData files. 

PrepData_targ_[target name].txt contains the relevant information on the target star observations themselves. An example:

```python
night beam tag mjd facility airmass bvc
20141123 A 0142 2456986.0135894674 McDonald 1.2989 22.851453
20141123 B 0143 2456986.0150596066 McDonald 1.3051 22.848429
20151106 A 0147 2457334.018069213 McDonald 1.1716 26.793554999999998
20151106 B 0148 2457334.0205925927 McDonald 1.1763 26.787232
20170128 A 0073 2457782.8031455 DCT 1.21 -6.283535294741422
20170128 B 0074 2457782.804542 DCT 1.21 -6.286789138278474
```

Most of these columns are self-explanatory. "tag" refers to the filenumber; if your data were reduced using the plp package, you should have data files with names like "SDCH_20151106_0147.spec.fits". The "tag" is the last four digits here. "bvc" refers to barycentric velocity ***correction***, which can be taken straight from the master log or calculated by astropy if coordinates, proper motions, and distances are input. We have found some errors in the master log coordinates and BVCs, particularly for data taken from McDonald, so only use its values at your own risk.

"night" means something more like "observation": a subset of data that corresponds to one independent RV measurement. This is not necessarily synonymous with a night in the normal sense of the word, as an actual night of data on a target can be split up into multiple observations, as often happens with intense RV monitoring campaigns and/or expected short-period signals. Separate observations within a night are designated with a subscript. For instance, the first file above could have instead looked like:

```python
night beam tag mjd facility airmass bvc
20141123_01 A 0142 2456986.0135894674 McDonald 1.2989 22.851453
20141123_01 B 0143 2456986.0145989231 McDonald 1.2994 22.850274
20141123_02 A 0144 2456986.0150596066 McDonald 1.3051 22.848429
20141123_02 B 0145 2456986.0154691237 McDonald 1.3089 22.847463
```

This splitting can be done somehow...shih-yun....?

PrepData_A0_[target name].txt contains the relevant information on the associated A0 star observations. An example:

```python
night tag humid temp zd press obs airmass
20141123 0146 NOINFO NOINFO NOINFO NOINFO McD 1.3051
20170128 0056 36.0 -0.3 34.035 1031.0 DCT 1.21
20170216 NA NA NA NA NA NA NA
```

Only one A0 observation corresponds to each night (actual night). "temp" refers to the temperature at the observatory, "zd" to the zenith distance, and "press" to the atmospheric pressure. 

Note that for McDonald data, "NOINFO" is filled in some A0 columns because the information is not provided in the fits file headers. Such a night would still be used, but these parameters would be allowed to vary. However, "NA" means no A0 star was observed, and *igrins_rv* will automatically skip over such an observation and refuse to analyze it.

### The terminal command

Call as:
```python
(igrins_rv) --> python main_step0.py [target name]
```

With keywords

* -HorK : Specifies which band to process, default = K 
* -AM : Specifies maximum airmass difference allowed between TAR and STD (A0) stars, default = 0.25 
* -coord : GaiaDR2 coordinates of target star  at J2015.5, in decimal degrees, given in list format ([-XX.xx,-XX.xx]). 
* -pm : GaiaDR2 proper motion of target star  at J2015.5, in mas/yr, given in list format ([-XX.xx,-XX.xx]). 
* -dist : GaiaDR2 distance of target star at J2015.5, in pc, given as float
