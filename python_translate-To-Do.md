::from bencmark.py mostly::
* all methods should probably return something
* figure out Python's version of private and public
* investigate this message: "WARNING: reading as string array because float array failed"
* need to change class docstring to standard Python style so information isn't redundant but I also still have a record of all the included attributes and methods
* change docstrings to prescribe the function or method's effect as a command ("Do this", "Return that"), not as a description; e.g. don't write "Returns the pathname ...", instead write "Return the pathname..."
* consider changing to using curl instead of wget in benchmark (and remove part about adding Mac wget directory)
* build top-level scripts for actually interfacing with users
* put together report generation
      * plotting
      * markup tex file
      * spreadsheet file
* consider changing from os.system to subprocess
* put together frameworks to automatically run benchmarking across multiple machines from single script instance
      * do this in a parallel fashion
* consider changing numpy import in machine.py to import just what is needed
* figure out what classes should be included in single files (essentially how everything should be set up as an actual Python module)

::from machine.py mostly::
* I need to figure out if the downloading and untarring is something that we want to be timing.
* need to decide where to save the machine information (e.g. txt file somewhere)
      * do I retrieve all the information we want for the machine?
* the sharing and passing around of variables is really a mess between the benchmark and machine classes right now
* need to include check for trying to use dataURL when it is set to None in the parameters dictionary
* need to check that running version of CASA matches the data set name given
* need to decide where scriptDir really needs to be, i found upon testing machine that things aren't actually setup to be running from a directory that isn't the actual scriptDir itself (d'oh)
* need to make real decision on what outFile should be in runBenchmarks
* could shorten up lines that use the jobs dict by defining variables local to the particular method for the parts needed e.g. look under runBenchmarks in the for loop that actually runs the benchmarks
* need condition for only extracting and running calibration or imaging
* need to figure out how to deal with Mac not having lustre access for data that is stored in my lustre area
* add option to remove tar files?
* include docstring for __init__ methods?
* how could updating parameters.py be automated or made easier for humans?
* figure out how to make download and setup easy for people starting benchmarking