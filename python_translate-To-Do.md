1. **[done]** investigate this message: "WARNING: reading as string array because float array failed"
    * had to do with readcol.py assuming row inputs to numpy.asarray were of type float when our usage always includes a string
1. **[done]** can I find a way to intercept all stdout stuff so that I can keep the terminal clean?
    * found a way to manipulate the stdout and stderr, C-level, file descriptors so whatever is set in CASA is irrelevant
1. the sharing and passing around of variables is really a mess between the benchmark and machine classes right now
    * this should probably be down-prioritized for later, after more of the overall structure is in place so I can get a handle on what each part should do on its own and when combined
    * Looks like scriptDir should not be in either machine or benchmark classes but in the top-most wrapper script that I create for running everything. This is because if someone is using either class then they have Python pointed at the directory that holds the source code, and if that directory does not contain the entire package that is their problem.
    * I think CASAglobals will depend on how the subprocess breakdown works when I construct the level above the machine class.
1. **[done]** need to decide where scriptDir really needs to be, i found upon testing machine that things aren't actually setup to be running from a directory that isn't the actual scriptDir itself (d'oh)
    * I don't understand what I meant when I originally wrote this haha Things seem to be working correctly when running CASA from a directory that is not the scriptDir and even specifying a workDir that is not the directory CASA was launched in.
1. **[done]** need condition in machine class for only extracting and running calibration or imaging
    * can hack the dataSets input to machine initialization so that you can run different "batches" of cal, im or both
        * since the elements of dataSets aren't checked for uniqueness you could put the same data set more than once, then have the corresponding nIters, skipDownloads and stages value
        * e.g. dataSets = ['antennae', 'antennae', 'antennae'], nIters = [2, 3, 5], skipDownloads = [False, False, False], stages = ['cal', 'im', 'both'] would run the antenna calibration 2x, imaging 3x and both 5x
1. **[done]** need to make real decision on what outFile should be in machine.runBenchmarks
1. **[done]** could shorten up lines that use the jobs dict by defining variables local to the particular method for the parts needed e.g. look under runBenchmarks in the for loop that actually runs the benchmarks
1. **[done]** need to include check for trying to use dataURL when it is set to None in the parameters dictionary
    * I don't explicitly check for the dataPaths being None but in the benchmark class it will raise an exception in the __ init __ method when it tries to run os.path.isfile on a NoneType
    * while this won't give an exact error message specifically related to what the benchmark class is trying to accomplish I think it is sufficient that it does not even finish constructing the object instance
1. **[done]** need to check that running version of CASA matches the data set name given
1. **[done]** is the way a failure is handled in doScriptExtraction correct?
    * added a print statement from doScriptExtraction that mentions how the class is handling the failure
1. **[done]** need to decide where to save the machine information (e.g. txt file somewhere)
    * changed my mind about this being done, I decided that machine_info and machine_wrapping.log would be better in the machine working directory instead of the benchmark working directory
    * make sure when I change this that all of the machine_wrapping.log content is in the single file (currently it is split between each data set)
    * info retrieved:
        * OS
        * lustre access
        * Python version
        * CASA version and revision
        * total physical memory
        * total number of physical cores
        * CPU frequency
1. **[done]** I need to figure out if the downloading and untarring is something that we want to be timing.
    * yeah, why not? it's already setup and is all that is stored in the download_and_extract.log file
1. **[done]** consider changing to using curl instead of wget in benchmark (and remove part about adding Mac wget directory)
    * switched over to curl since it is more generally available (both linux and Mac have it in their standard command directories)
1. **[done]** consider changing from os.system to subprocess
    * only had to change one use in benchmark.downloadData
    * actually increased security as it disallows shell injection
1. **[done]** consider changing numpy import in machine.py to import just what is needed
    * did some reading on this and found out that from <module> import <function> takes the same amount of time upon import (check this out http://programmers.stackexchange.com/questions/187403/import-module-vs-from-module-import-function)
    * gave me an excuse to clean up my imports
1. **[done]** include docstring for __init__ methods?
    * yes, added docstrings
    * also placed parameters there (that I had been storing in the class docstrings)
1. **[done]** need to figure out how to deal with Mac not having lustre access for data that is stored in my lustre area
    * copied data sets to the Mac RAID array (elric)
1. **[done]** add option to remove tar files?
    * yes, I've added a method called removeTarDir to benchmark class
1. **[done]** do I need to have both uncal and cal attributes in benchmark class? are they mutually exclusive so I never need to store both?
    * I was able to get rid of the uncal and cal distinctions
1. **[done]** figure out Python's version of private and public
    * prefixed some instance variables and methods with an underscore to signify the closest thing to private in Python
1. **[done]** all methods should probably return something
    * I don't believe this anymore. The status of the method's completion can be encoded in a return value but it seems more informative to have exceptions for errors that I check for and then if it completes then that's the end of the story. No need to decipher what True/False or 0/non-zero return codes mean.
1. **[done]** change docstrings to prescribe the function or method's effect as a command ("Do this", "Return that"), not as a description; e.g. don't write "Returns the pathname ...", instead write "Return the pathname..."
1. **[done]** should add some reporting (print statements) from the machine class so we know what is happening, especially as it loops over many data sets and iterations
    * just put a few in for now
1. **[done]** think about changing the philosophy of printing things to the terminal to sending those reports to log files
    * added quiet parameters to benchmark and machine so that the terminal messages can be turned off
    * those messages are always written to benchmark/machine_wrapping.log files however
1. **[done]** need to change class docstring to standard Python style so information isn't redundant but I also still have a record of all the included attributes and methods
1. put together report generation
    * plotting
    * markup tex file
    * spreadsheet file
1. put together frameworks to automatically run benchmarking across multiple machines from single script instance
    * do this in a parallel fashion
    * can we have some diagnostic printing to terminal at this stage?
    * think about removal of casapy and ipython log files from remote machines
    * get prelude handling setup for benchmarking on Mac as well
    * think about how this would work starting on a linux workstation **AND** on a Mac
    * how do we tell the script what will be benchmarked, how many times and on what machines?
    * look for places where setting a variable can be used so that several function calls can use that instead of building the filename (or whatever) in multiple places (reduce chance of something changing and missing a spot where it is used)
    * document the fact that you need passwordless ssh setup to run top_level.py for remote machines
    * document the fact that prelude.py is modified when using this
    * rename top_level.py and remote_machine_worker.py to something better
1. **[done]** fix top_level.py so that it can be executed from within workDir (see translation notes entry on 2015-06-11)
1. check that I'm happy with the attribute/parameter list orders
1. make sure all methods print/write diagnostic messages that it makes sense for
    * benchmark.useOtherBmarkScripts and benchmark.emptyCurrentRedDir should probably have some
    * methods starting with `_` should probably not
1. figure out what classes should be included in single files (essentially how everything should be set up as an actual Python module)
    * see translate log 2015-05-23 entry
1. build top-level scripts for actually interfacing with users
1. change git clone call in top_level.py when/if python_translate is merged into master
    * `-b python_translate` part needs to be removed in that event
1. figure out how to make download and setup easy for people starting benchmarking
1. need to make a list of the things that need to be updated so the next item can be done without missing anything
    * updating Python scripts to new CASA version for the data sets we just took from manual reductions
    * copy that updated script to elric for Mac
    * if new data sets are added that are stored in lustre they also need to be placed on elric
    * update parameters.py
1. how could updating parameters.py be automated or made easier for humans?
1. get to the bottom of the listCASATasks stuff where it prints out the modules that are not in the script but are in the running version of CASA (does it matter that the script internal variable does not match the running CASA tasklist since I automatically update the internal variable? maybe update extractCASAscript.listCASATasks so that check can be ignored)