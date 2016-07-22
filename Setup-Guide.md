Launch the MARS Data Review Tool with the following steps:

1. Launch MATLAB R2014b +
2. Navigate to the MDRT root directory (contains review.fig and review.m)
3. Type "review" in the command window and press enter

The following window will launch:
[[images/MDRT-review-GUI-v0.4.3.png]]


MDRT looks for "review.cfg" in its root directory. This is a basic configuration file that keeps track of important directories, including the working directories for any data the user is reviewing. The tool will generate a blank configuration file in the root directory if it is missing.

It is a good idea to set valid working directories in the review tool GUI as soon as you run the tool for the first time. Once these paths are set, click "Save Config" to ensure that all elements of the tool function properly, and that the settings will be preserved for subsequent uses.