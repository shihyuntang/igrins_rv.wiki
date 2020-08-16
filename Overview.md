For a detailed understanding of how **igrins_rv** works and how it should be run, **it is highly recommended that the user reads the associated paper, X**.

**igrins_rv** is divided into four main steps: Setup, Telluric Modelling, Initial Convergence, and Analysis. Each is provided in the package as a separate file and # can be run from the command line with keywords specifying all relevant information.

All steps are run as 
```python
(igrins_rv) --> python main_stepX.py [target name] [keywords]
```
where X is the step number (0-3) and information on the keywords for the step can be found with

```python
(igrins_rv) --> python main_stepX.py [target name] -h
```

The -h command here means --help.

---
[<-- Previous Step: Installation](https://github.com/shihyuntang/igrins_rv/wiki/Installation)
&nbsp; &nbsp; &nbsp; &nbsp;
[--> next Step: Input-1D-spectra](https://github.com/shihyuntang/igrins_rv/wiki/Setup:-Input-1D-spectra)


