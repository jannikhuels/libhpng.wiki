The following commands can are provided by the shell application in the _Main.java_ class. To use a command, the command simply has to be entered and confirmed with the return key. Options (mandatory or not) have to be added after the command and a blank space, with the option name (starting with "--") and followed by a blank space and the option value.

Within the tool, an overview of all commands can be requested with the command **help**.

1. Read in an HPnG model file in XML format: **read**
 - Mandatory option **--p** _filepath_: String containing the file path of the xml file.

2. Parse a Model Checking property (without checking) and get an output of the formula tree: **parse**
 - No option is required. The property has to be entered after returning the shell option.

3. Model check a property by simulating the HPnG model: **check**
 - No option is required. The property has to be entered after returning the shell option.
 - The command is only available after a model has been read in.

4. Plot the fluid level of all continuous places by simulating the HPnG model: **plot**
 - Mandatory option: **--t** _maxtime_: Decimal with the maximum time of simulation.
 - The command is only available after a model has been read in.

5. Change the path of the application log file: **change logfile**
 - Mandatory option **--n** _path_: String containing the new file path for the log file.

6. Change a simulation parameter: **change _parametername_**
 - _parametername_ can be: 
    + **confidencelevel**: confidence level of confidence interval
    + **correctness indifference level**: correctness indifference level required for the hypothesis tests Gauss-SSP and SPRT
    + **fixedruns**: number of runs for simulation (used if set to fixed number)
    + **guess**: guess paremeter required for hypothesis tests Azuma and Darling    
    + **halfintervawidth**: half width of the confidence interval
    + **logfile**: path of the log file
    + **minruns**: minimum number of runs
    + **maxruns**: maximum number of runs
    + **numberofcalculations**: number of calculations of confidence intervals
    + **correctness indifference level**: power indifference level required for the hypothesis tests Gauss-CI, Chernoff CI and Chow-Robbins
    + **testruns**: number of hypothesis test runs 
    + **type1Error**: type-1-error of the hypothesis test
    + **type2Error**: type-2-error of the hypothesis test   
 - Mandatory option: **--n** _newvalue_: Number or decimal with the new parameter value.

7. Set algorithm used for hypothesis testing: **set hypothesis algorithm**
 - Mandatory option: algorithm abbreviation: GSSP, SPR, GCI, CCI, CR, Azuma, Darling

8. Set confidence interval approach: **set interval type**
 - Mandatory option: approach abbreviation: Standard, Wald, CP, Score, adjWald

9. Set simulation to fixed number of runs: **set fixedruns**
 - No option is required.

10. Set simulation to optimal number of runs (defined by given parameters): **set optimalruns**
 - No option is required.

11. Enable / Disable printing the results of single simulation runs: **printresults on/off**
 - No option is required.

12. Print all simulation parameters and settings: **printparameters**
 - No option is required.

13. Store parameters and settings into the configuration file: **storeparameters**
 - No option is required.

14. Load parameters and settings from configuration file: **loadparameters**
 - No option is required.

You can find a description for the [required model file](https://github.com/jannikhuels/libhpng/wiki/The-required-model-file) and the syntax of the [Model Checking properties](https://github.com/jannikhuels/libhpng/wiki/Model-checking-properties) in this section.