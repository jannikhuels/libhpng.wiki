The following commands can are provided by the shell application in the _Main.java_ class. To use a command, the command simply has to be entered and confirmed with the return key. Options (mandatory or not) have to be added after the command and a blank space, with the option name (starting with "--") and followed by a blank space and the option value.

1. Read in an HPnG model file in XML format: **read**
 - mandatory option **--p** _filepath_: String containing the file path of the xml file.

2. Parse a model checking property (without checking) and get an output of the formula tree: **parse**
 - no option is required. The property has to be entered after returning the shell option.

3. 

. Change the path of the application log file (note: this is not the shell log): **change logfile**
 - mandatory option **--n**: String containing the new file path for the log file.



You can find a description for the [required model file](https://github.com/jannikhuels/libhpng/wiki/The-required-model-file) and the syntax of the [Model Checking properties](https://github.com/jannikhuels/libhpng/wiki/Model-checking-properties) in this section.