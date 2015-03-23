1. **[done]** investigate this message: "WARNING: reading as string array because float array failed"
    * had to do with readcol.py assuming row inputs to numpy.asarray were of type float when our usage always includes a string
1. **[done]** can I find a way to intercept all stdout stuff so that I can keep the terminal clean?
    * found a way to manipulate the stdout and stderr, C-level, file descriptors so whatever is set in CASA is irrelevant
1. the sharing and passing around of variables is really a mess between the benchmark and machine classes right now
1. need to decide where scriptDir really needs to be, i found upon testing machine that things aren't actually setup to be running from a directory that isn't the actual scriptDir itself (d'oh)
1. need condition for only extracting and running calibration or imaging
1. need to make real decision on what outFile should be in runBenchmarks
1. could shorten up lines that use the jobs dict by defining variables local to the particular method for the parts needed e.g. look under runBenchmarks in the for loop that actually runs the benchmarks
1. need to include check for trying to use dataURL when it is set to None in the parameters dictionary
1. need to check that running version of CASA matches the data set name given
1. need to decide where to save the machine information (e.g. txt file somewhere)
    * do I retrieve all the information we want for the machine?
1. I need to figure out if the downloading and untarring is something that we want to be timing.
1. consider changing to using curl instead of wget in benchmark (and remove part about adding Mac wget directory)
1. consider changing from os.system to subprocess
1. consider changing numpy import in machine.py to import just what is needed
1. include docstring for __init__ methods?
1. need to figure out how to deal with Mac not having lustre access for data that is stored in my lustre area
1. add option to remove tar files?
1. figure out Python's version of private and public
1. all methods should probably return something
1. change docstrings to prescribe the function or method's effect as a command ("Do this", "Return that"), not as a description; e.g. don't write "Returns the pathname ...", instead write "Return the pathname..."
1. need to change class docstring to standard Python style so information isn't redundant but I also still have a record of all the included attributes and methods
1. put together report generation
    * plotting
    * markup tex file
    * spreadsheet file
1. build top-level scripts for actually interfacing with users
1. put together frameworks to automatically run benchmarking across multiple machines from single script instance
    * do this in a parallel fashion
1. figure out what classes should be included in single files (essentially how everything should be set up as an actual Python module)
1. figure out how to make download and setup easy for people starting benchmarking
1. how could updating parameters.py be automated or made easier for humans?
1. get to the bottom of the listCASATasks stuff where it prints out the modules that are not in the script but are in the running version of CASA (does it matter that the script internal variable does not match the running CASA tasklist since I automatically update the internal variable? maybe update extractCASAscript.listCASATasks so that check can be ignored)