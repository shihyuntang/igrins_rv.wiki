
***
*Updates RV uncertainty estimates to take into account uncertainty in vsini.*
***

This step takes two runs of Step 3, one with vsini held fixed at the best guess value and one with vsini held fixed at the best guess value plus or minus one sigma, and uses the difference between the two to produce updated RVs and uncertainties. For the most part, the uncertainties should change little (1 m/s), but for high vsini (> 15 km/s) objects, they may increase by ~5 m/s or so.
                                     

### The terminal command
Call as:
```python
(igrins_rv) --> python main_step4.py [target name] [keywords]
```

With keywords

* -run1 : First step3 run that will be used, the one with vsini held fixed AT THE BEST GUESS. Takes the string that suffixes 'RV_results_', e.g. for 'RV_results_1', you would set this to '1'.
* -run2 : Second step3 run that will be used, the one with vsini held fixed at the best guess PLUS OR MINUS SIGMA.
* -HorK : Which band to process? H or K?. Default = K

Keywords -run1 and -run2 are mandatory.