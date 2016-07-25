The following commands can are provided by the shell application in the _Main.java_ class. To use a command, the command simply has to be entered and confirmed with the return key. Options (mandatory or not) have to be added after the command and a blank space, with the option name (starting with "--") and followed by a blank space and the option value.

1. Read in an xml model file: **read**
 - mandatory option _--p_: String containing the file path of the xml model file.

2. Change the path of the application log file (note: this is not the shell log): **change logfile**
 - mandatory option _--n_: String containing the new file path for the log file.

3. Parse a model checking formula (without checking) and get the formula tree: **parse**
 - no option is required. The formula has to be entered after returning the shell option.

(Simulation commands still missing here!)

You can find a description for the [required model file](https://github.com/jannikhuels/libhpng/wiki/The-required-model-file) and the syntax of the [model checking formulas](https://github.com/jannikhuels/libhpng/wiki/Model-checking-formulas) in this wiki.