We provide logging structs in both planning packages that can be used to print data variables to files for visualization and debugging. By default, the logged outputs are saved to a `debug` sub-folder in the respective packages. The relevant outputs from the mapping/planning modules are saved in formats so that they can be loaded directly in MATLAB.

For details about logging functionalities, please refer to the logging header, `logger.h`, in the respective packages. Note that the interfaces are unique to [discrete](https://github.com/ethz-asl/tmplanner/blob/master/tmplanner_discrete/include/logger.h) and [continuous](https://github.com/ethz-asl/tmplanner/blob/master/tmplanner_continuous/include/logger.h) variable monitoring due to differences between the algorithms.

***

## Example