Welcome to the ``IGRINS RV`` wiki page!\
This Wiki page in currently under construction...
``IGRINS RV`` is **NOT fully** public available yet!

News:
* **2021/01/29: `IGRINS RV` v0.9.6-beta.1 public beta is ready for JOSS review!!\
(update the ability to process IGRINS data at Gemini South)**
* 2020/12/05: `IGRINS RV` v0.9.5-beta.1 public beta is under internal review and testing!!\
(update with modeling the flux suppression effect)
* 2020/08/04: `IGRINS RV` v0.9-beta.1 public beta is under internal review and testing!!
* 2020/06/23: `IGRINS RV` v0.85 is under internal review.. will come to public soon!!


***
After [installing](https://github.com/shihyuntang/igrins_rv/wiki/Installation) all the required packages, the best way to learn how `IGRINS RV` works is to play with the example data, following the steps in [Demo Run With Example Data of GJ281](https://github.com/shihyuntang/igrins_rv/wiki/Demo-Run-With-Example-Data-of-GJ281). While you are waiting for the runs of the example code to finish, please read the following pages so you can get a sense of how to change the commands in the examples to fit your OWN science targets:
* [Installation](https://github.com/shihyuntang/igrins_rv/wiki/Installation)
* [Overview and Workflow](https://github.com/shihyuntang/igrins_rv/wiki/Overview-and-Workflow)
   * [Setup: (plp) Input 1D spectra](https://github.com/shihyuntang/igrins_rv/wiki/Setup:-plp-Input-1D-spectra)
   * [Setup: PrepData Files (Step 0)](https://github.com/shihyuntang/igrins_rv/wiki/Setup:-PrepData-Files)
   * [Setup: Stellar Templates](https://github.com/shihyuntang/igrins_rv/wiki/Setup:-Stellar-Templates)
* Main RV program
   * [Step 1: Telluric Modelling](https://github.com/shihyuntang/igrins_rv/wiki/Step-1:-Telluric-Modelling)
   * [Step 2: Initial Convergence](https://github.com/shihyuntang/igrins_rv/wiki/Step-2:-Initial-Convergence)
   * [Step 3: Full Analysis](https://github.com/shihyuntang/igrins_rv/wiki/Step-3:-Full-Analysis)
   * [Step 4: vsini Uncertainty Calculation](https://github.com/shihyuntang/igrins_rv/wiki/Step-4:-vsini-Uncertainty-Calculation)
* [FAQ](https://github.com/shihyuntang/igrins_rv/wiki/FAQ)

**Example data**:
1. Under the `plp/indata/`. Contain raw spectral image for testing all `plp` related steps.
2. Under the `igrins_rv/Example/`. Contain 1D spectra reduced spectra for testing all `IGRINS RV`  related steps.
> If you are only testing the function of `IGRINS RV`, please skip all steps related to `plp`.


***
Please cite these papers if you use ``IGRINS RV``:
* `` igrins plp v2.2.0`` paper https://zenodo.org/record/845059#.Xzlp5C0wJQI
* ``Telfit`` paper https://ui.adsabs.harvard.edu/abs/2014AJ....148...53G/abstract
* ``IGRINS RV paper (coming soon!)``


