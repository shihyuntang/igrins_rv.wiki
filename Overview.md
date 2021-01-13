***

*For a detailed understanding of how `IGRINS RV` works and how it should be run,\
it is **HIGHLY** recommended that the user reads the associated paper, [Coming soon]().*

***

Example data files are provided for user to follow the step by step tutorials below.

**igrins_rv** is divided into three main steps: **Telluric Modeling**, **Initial Convergence**, and **Analysis**. There are also two other steps that can be run, depending on the user and their science. Each step is provided in the package as a separate file and can be run from the command line with keywords specifying all relevant information.

All steps are run as 
```
(igrins_rv) --> python main_stepX.py [target name] [keywords]
```
where X is the step number (0-4) and information on the keywords for the step can be found with

```
(igrins_rv) --> python main_stepX.py [target name] -h
```

The -h command here means --help.

## Workflow 
