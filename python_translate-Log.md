##### 2014-10-3
* started to seriously plan my attack on this project
* most of it is living on the whiteboard right now but I should put it into a document (or here) at some point
* main idea is to use what I can from the repository in the structure I have laid out so far, build/translate everything else I need, put it all into Python and (best case scenario) make it object oriented
* an important thing that I need to keep in mind is having the ability to cope with new versions of CASA and swapping in and out of CASA guides baked into the structuring
    * less periodic things can be more or less left to changing code but that type of stuff NEEDS to be well documented so it's an easy procedure to just plug through
* the first major step will be to put together the class that makes up the lowest level (or single benchmark on a single machine)
* the first step of THAT will be to translate the portion of
   benchmark.sh that acquires the data into Python
    * I also need to think about how to structure this little part: will it be a method of a class, just a function (hopefully not), some kind of class all it's own (I don't expect it)...
    * I haven't thought about things at this granularity yet
* I might want to factor out the `time.time` and `time.clock` bracketing junk I have to do a bit in benchmark.py
* I want to make this whole thing run independently of where you start CASA from. So have a working directory or something specified when you start it up but not need it to be the current directory.
* I started writing a benchmark class in /lustre/naasc/nbrunett/bench_code_devel/python_translations/benchmark.py
    * so far I wrote a constructor (`__init__`) and have mostly ironed out two public methods (`benchmark.downloadData` and `benchmark.extractData`)
    *pretty much completed the translation of the `extractionTest` function from benchmark.sh of the old repo
* where I am leaving this off is that I do not know if I should have that bit about removing preexisting data (the execution directory)
    * at the least I don't really know if it should go in the `benchmark.extractData` method maybe it can be it's own method so it can be smarter without muddying up the other methods or maybe it belongs in the `benchmark.downloadData` method
* and right before I left I realized the `/usr/bin/time -v` command that is used in benchmark.sh 3 vital times is much more comprehensive than I first realized thus making my silly little Python attempt a piece of junk in comparison
    * this time thing NEEDS to be addressed

##### 2014-10-4
* I am resolving to make the new code as portable as possible (within the confines of the standard Python install with CASA)
    * e.g. using `shutil.rmtree('/my/dir')` rather than `os.system('rm -rf /my/dir')`
    * then again I like `wget`... (tough decisions)
* decided to do a check in `benchmark.__init__` for a previous run directory and then made a `benchmark.removePreviousRun` method
    *this will push the decision to get rid of it upstream so that I can have a parameter or something for the user to enter if they want to get rid of that directory
    * not sure yet how this will fit into my wanting to make the whole package independent of what directory it is run from
* I think this marks the completion of translating the `extractionTest` function from benchmark.sh of the old repo
* next step is to test what I have so far on some small .tgz file I can download

##### 2014-10-7
* I need to figure out the public and private stuff for Python classes

##### 2014-10-14
* tested methods and attributes for benchmark class pretty well
* I think everything is good so far
* Next I will work on how to run the pre-existing script extractor
* so far I have made a method to run the script extractor in the benchmark class
    * I think I want to split that up into a calibration script extraction and imaging extraction, probably just with an argument to that method
    * that will let the benchmark be just dedicated to calibration, imaging or still do both
* also added a method `benchmark.makeExtractOpts` to make the options object that needs to get fed into `extractCASAscript.main`
    * I want to make that a private method
    * best case would be to avoid having to do that options stuff at all but I don't know if I'd be able to get around it
* tested `benchmark.runScriptExtractor` and it worked
* also added workDir, calibrationURL and imagingURL input arguments to `benchmark.__init__`
* before writing anymore code I should seriously figure out how I want to put this into GitHub

##### 2014-10-15
* made a python_translate branch from the original Git repository
* put benchmark.py in the repo
* updated the associated README to mention the files used in the translation
* once I get all the base functionality into the benchmark class I want to begin adding the additional functionality and cementing the overall architecture before moving on to the level of multiple benchmarks
    * this should include fleshing out directories and file references
    * cleaning up the code
    * making sure all the functionality in the old version is appropriately included in this version
    * adding proper help documentation to the class and methods
    * setting methods and attributes to public and private appropriately
    * generally dealing with whatever notes I have sitting around in the code as comments
* got the `runGuideScript` method into benchmark class
* this needs to be tested
* I'm not sure about the .summary file thing going up one directory yet
* also not sure about keeping this notes file around
* I think when I get the base stuff tested I should read through here before moving on to the stuff I mentioned on this day above

##### 2014-10-16
* implemented standardized directory structure (at least I think I got all the places it needed to be used
* added `writeOutFile` method to benchmark class
* fiddled with the attributes a bit
* I'm not sure how to incorporate the ../benchmark.summary file into the structure I've started to use
    * I'm not even entirely certain how it worked in the old version, especially since the only testing with the benchmark I've done crashes before it gets there when exiting CASA :P

##### 2014-10-28
* started testing the benchmark class methods
* everything worked up to the point where I wanted to run the actual CASA guide script (crashed because it ran into using F instead of False)
* did some investigating and found that you can pass globals into `execfile` so I now grab the CASA globals outside of benchmark, pass it through into the `execfile` calls for the CASA guide scripts and then `execfile` knows about all the oddities of the CASA environment
* I've decided that I should probably be raising exceptions whenever something isn't right (required argument not included) which will replace all of the print, return pairs
    * the only thing is I lose my reporting convention which gives the class and method that the problem is coming from
* I would feel better I think if I could go through each method of the benchmark class and do testing on it individually (or at least as individual as possible) and try all the conditionals out
    * then once I'm satisfied with things I want it to keep a record somehow of things that have been tested which can be updated as new things are added to remind myself to go in a retest/test the new stuff
    * this could even be some comments in each method that describe when I last tested things or more specifically what I tested

##### 2014-10-29
* more testing and debugging trying to get a benchmarking script to run
* I'm wondering that since I pass the CASA globals into the benchmark class if I need to have all those task imports in the benchmark file
* benchmark ran through successfully (at least there were no crashes)

##### 2014-10-30
* trying a benchmark run without all the CASA task import stuff in the benchmark.py file
* it worked so I have removed all this importing:

>     from taskinit import *
>     import casadef
>     from listobs_cli import listobs_cli as listobs
>     from gencal_cli import gencal_cli as gencal
>     from wvrgcal_cli import wvrgcal_cli as wvrgcal
>     from flagdata_cli import flagdata_cli as flagdata
>     from flagmanager_cli import flagmanager_cli as flagmanager
>     from applycal_cli import applycal_cli as applycal
>     from split_cli import split_cli as split
>     from concat_cli import concat_cli as concat
>     from fixplanets_cli import fixplanets_cli as fixplanets
>     from gaincal_cli import gaincal_cli as gaincal
>     from plotcal_cli import plotcal_cli as plotcal
>     from bandpass_cli import bandpass_cli as bandpass
>     from setjy_cli import setjy_cli as setjy
>     from fluxscale_cli import fluxscale_cli as fluxscale
>     from delmod_cli import delmod_cli as delmod
>     from imview_cli import imview_cli as imview
>     from clean_cli import clean_cli as clean

* started adding standard Python style documentation for benchmark class attributes

##### 2014-11-7
* finished attribute and method documentation for benchmark class
* added standard Python style documentation for each method in benchmark class
* changed print and return pairs for missing values etc. to raising exceptions
* decided to keep fullFuncName stuff for when a method simply prints something e.g. "Downloading data" so that I know where the message comes from
* added indentation for fullFuncName messages that I tell to span more than one line

##### 2014-11-11
* did some cleaning in `benchmark.__init__` method
* tested that `__init__` made sure all attributes were defined once the object was instantiated
* tested all the conditionals in `__init__`

##### 2014-11-26
* tested conditionals in `createDirTree`
* added a little to the `createDirTree` docstring
* implement using the full function names in simple print statements
* decided I really need to think carefully about this previousDir stuff
* I think I'm happy with "in a vacuum" testing, finding other things will probably just have to happen as I run more "real" benchmarks as part of the devel process

##### 2014-12-02
* thinking about where parameter checking is done is important, especially as I make the machine class and I have methods that contain a bunch of keywords that are just passed right through to benchmark methods
* that issue also makes me wonder if inheritance could help here
    * maybe it's just a sign of too much infrastructure for the setup
* started writing a machine class in machine.py
* translated parameters.sh to parameters.py

##### 2014-12-03
* maybe some factoring of stuff out of the `__init__` methods would be a good idea
    * have that method initialize all of the attributes so we can't get an error about something not being defined
    * actually set/input/ask for the real values in dedicated methods like "setDataSets" etc.
    * this could alleviate confusion about inputting a ton of keywords into methods like "runBenchmarks"
* changed the benchmarks attribute of machine class to jobs which is a dict structured like so:

>     jobs = {'dataSetName1': {'benchmarks': [<instance1>,
>                                             <instance2>,
>                                             <instance3>],
>                              'nIters': int,
>                              'skipDownload': bool}
>             'dataSetName2': {'benchmarks': [<instance1>,
>                                             <instance2>],
>                              'nIters': int,
>                              'skipDownload': bool}
>             .
>             .
>             .
>            }

* had to put "x" at the start of a couple variable names in parameters.py since Python does not allow variable names to start with a number
* also had to move some comments away from line continuation characters (i.e. could have "None, \ #comment after line continuation is bad")
* got the `__init__` method for the machine class to work with at least one setup
* worked on getting `runBenchmarks` method working with parameters.py
* added check to `__init__` method of machine to make sure given data set names match what is available in parameters.py

##### 2014-12-04
* put scriptDir back into `__init__` for benchmark class because it's needed if the benchmark class is used on its own without machine
* removed unnecessary else statements after raise statements that check the validity of parameters in benchmark.py. e.g.

>     if calibrationURL == '':
>         raise ValueError('URL to calibration CASA guide must be given.')
>     else:
>         self.calibrationURL = calibrationURL

* fixed "indent" variables used for printing to include two extra spaces for the ": " that is appended to fullFuncName in benchmark.py and machine.py
* ran a test_benchmark_curr_dir.py to generate the directory tree and log files associated with a benchmark run
    * doing this so I can get a handle on what those files should be named, where they should go and how the machine class will work with the log files
* realized that some of my log files were getting overwritten because of the way I was assigning `CASAglobals = globals()` in my testing script
* started running another benchmark test to see if the logs come out correctly if I use `CASAglobals = copy.copy(globals())`
* I also am noticing that it really looks like redirecting stdout is not working properly in `benchmark.runGuideScript`

#####2014-12-05
* solved the log files being overwritten problem in `benchmark.runGuideScript`
    * the `self.CASAglobals` dictionary was being modified in the calibration script so when it got passed to the imaging script with `execfile`, some of the variable names were colliding and making dumb things happen
    * fixed it by checking the dict after calibration script for things added and "pop"ping them off
* gave up on the commented file stuff in `benchmark.runGuideScript` since it really just looked like it was a really complicated way of copying the .summary file up (../) one directory
* did some testing for getting all output to be redirected to where I want by setting `sys.stdout` but it looks like some tasks (plotcal, clean, ...) just ignore `sys.stdout`
* setup casalog output to be sent to .py.log files for calibration and imaging respectively
* decided on the "pertinent" log files I want to copy over to all_logs/ directory (.benchmark.txt and .benchmark.txt.summary) and implemented necessary copies
* ran a benchmark test with final set of log file operations in place just to make sure everything lands where it should and has appropriate names
* realized yet again that the scriptDir situation is not as it needs to be
* ran a machine test with two iterations of NGC and it worked!
* added `makeReport` function to machine.py for pulling out total times from .summary files and doing the calculations for making a row like Anand's last benchmark report
* kicked off Antenna running 3 times in a row on multivac64 with a super rudimentary use of `makeReport` at the end
    * worst case something new breaks and I learn that something needs debugging for a new data set
    * best case it works perfectly, I get my Antennae benchmarking done for Mark and I create a fallback example that I got everything done for my week deadline

##### 2014-12-06
* the big Antennae run crashed with `HTTPError: HTTP Error 500: Internal Server Error` while trying to extract the script from the web on the third execution (of course)
    * I might want to try putting in a try statement that will check try extracting the script like 3 times, with 10 seconds or 1 minute delay between, and then if still no good move on, or exit, more gracefully
* added some conditioning in `machine.runBenchmarks` around `benchmark.runScriptExtractor` to try only extracting the scripts once so there are less attempts to use a potentially unreliable URL
* added `useOtherBmarkScripts` to benchmark class
* ran a two iteration benchmark of NGC to test `benchmark.useOtherBmarkScripts` logic, my change of variables in `machine.runBenchmarks` (b) and hopefully the `machine.makeReport` usage at the end of test_machine_curr_dir.py
    * I got it to work! (after a little tweaking)
* created `benchmark.runextractCASAscript` where I factored out the call to `extractCASAscript.main` and put in some try logic for retrying the script URL 3 times after waiting 30 seconds
* renamed `benchmark.runScriptExtractor` to `benchmark.doScriptExtraction`
* added some conditionals for the script extraction not working so the script attributes aren't filled out and the status attribute is set to failure
    * tested this and it seems to work (at least when the URL isn't being a problem things seem to work properly)
    * added logic to `machine.benchmarks` that checks if script extraction worked and moves on to the next iteration if it didn't rather than plowing into trying to run the scripts
* started off a run on multivac64 for a single run of Antennae and 3 iterations of NGC all in a single machine instance (1st real test of multiple data sets like this)
    * I did one of Antennae because I actually have 2 perfectly good benchmarks last night before I hit that `HTTPError` and then doing 3 of NGC will be a good start for that data set
    * it worked!
* thought of eventually adding some functions to parameters.py
    * adding an entirely new parameter dictionary
    * modifying values in a pre-existing parameter dictionary
* I need to rethink the attributes lists in the class docstrings since they are somewhat redundant with the parameters lists. I do like to have a complete record of the class attributes though... :/
* cleaned up documentation and comments in both machine.py and benchmark.py

##### 2014-12-09
* removed outString attribute from benchmark class
* renamed `benchmark.writeOutFile` to `benchmark.writeToOutFile`
* each time the outString variable was populated I now make an internal call to `benchmark.writeToOutFile`
    * this means external calls to that method are not needed anymore
    * got rid of the call to `writeOutFile` in `machine.runBenchmarks`
* removed previousDir attribute from benchmark class
* added `removeCurrentRedDir` method to benchmark class
* added call to `benchmark.removeCurrentRedDir` in `machine.runBenchmarks`
    * added cleanUp keyword argument to `machine.runBenchmarks` to determine if `benchmark.removeCurrentRedDir` is executed after the scripts are run
* added docstring to `machine.runBenchmarks`

##### 2014-12-10
* changed `removeCurrentRedDir` to `emptyCurrentRedDir` in benchmark class
    * made it so everything in that directory is removed except for the calibration and imaging scripts
    * changed the name of that method call in `machine.runBenchmarks`
* changed currentWorkDir in benchmark to be YYYY_MMM_DDTHH_MM_SS-benchmark instead of ending with the hostname
* changed the data set directory naming in machine to be the data set name plus '-' + hostname
    * kicked off a big job on multivac64 for 3 iterations of NGC and Antennae to test that name change
    * it worked

##### 2014-12-11
* added 2012.1.00912.S for CASA 4.2 to parameters.py
    * testing with 3 more iterations on multivac64
    * it worked!
* added some info about updating parameters.py to README
* fixed a bug in `extractCASAscript.listCASATasks` that cut two characters off end of task names that were in parentheses or brackets instead of just one
* updated all of the old casa_tasks dicts (except for 3.3 because we don't have that installed)
    * added a 4.2 dict for casa_tasks
* added this line to `benchmark.__init__` that makes sure the casa_tasks list in `extractCASAscript` is filled with the current version of CASA:

>     extractCASAscript.casa_tasks = extractCASAscript.listCASATasks()

* added info about not needing to update the casa_tasks list in `extractCASAscript` to the README
* generalized `benchmark.runGuideScript` and added stage parameter to determine which script (calibration or imaging) should be executed
    * added new call with stage parameter to `machine.runBenchmarks`
* generalized `benchmark.doScriptExtraction` and added stage parameter like above
    * added new call with stage parameter to `machine.runBenchmarks`

###### later on
* fixed a couple missing parentheses in benchmark.py
* changed the extractLog `open` calls from 'w' to 'a' since making it general would mean that file would get overwritten if >= 2 scripts are extracted
* added listTasksOut attribute to benchmark class to hold the couple of lines output by `extractCASAscript.listCASAtasks`
    * these lines are the report of what tasks are in the module but not CASA and vice versa
    * added a couple lines to `benchmark.doExtractScript` that write those lines to extractLog, but only if it is the first time a script is being extracted
    * this will make sure the info is only reported once and right at the top of the log
    * will probably always be two empty sets but if they ever aren't empty that would signify an issue likely
* changed script names for 2012.1.00912.S on disk and in parameters.py
* tried removing CASAglobals attribute from benchmark class
    * added CASAglobals keyword to `runGuideScript` method
    * removed stuff about removing newly added variables from CASAglobals dict
    * this didn't work, still need to remove things added
    * ran a single iteration test of 2012.1.00912.S to see if this worked, I can just delete my local repo and re-clone the remote one if this totally borks things up
    * maybe what I should do is send in CASAglobals into machine normally but feed a copy.copy version into `runGuideScript`
    * kicked off a test of this
    * this worked but I'm not sure this is how I want things setup
    * made it so `globals()` is just passed into machine and then into `benchmark.runGuideScript` but that method removes anything new added during running the scripts
    * that worked, I'm committing it

##### 2015-01-29
* did some tweaking of benchmark.py to try to finish off making it possible to run either calibration or imaging alone (obviously in addition to the option of doing both)
    * ran test of calibration alone on NGC3256 Band 3 (looks like it worked)
    * ran test of imaging alone on NGC3256 Band 3 (looks like this worked too!)
* also fixed some things in the docstrings (that's a constant process :P)

##### 2015-03-06
* tracked down the cause of the `WARNING: reading arrays as strings...` message
    * readcol.py starts by assuming the input rows are all floats and since our usage always includes a string to start then it gives that warning before switching to treating it as a float
    * I added verbose=False to the `readcol` call in casa_call.py which simply turns off the print statement for that message
    * not the best because the verbose setting prints messages when things could be potentially wrong but until Adam Ginsburg gets around to making that smarter I don't want that ambiguous message floating around in my results
* worked more on intercepting all CASA output to the terminal and redirecting it to text files
    * I think I have something that may work (has worked on the NGC 3256 calibration so far)
    * the method needs some fine-tuning and to be applied to the rest of the places where it's needed so I haven't committed anything yet
    * I hope to give more details later when I get it the way I like and finally commit things
    * for the record, the method I am using came from the `pytest` module

##### 2015-03-23
* setup the `pytest` terminal redirect workaround in the other areas where it is needed in benchmark.py
* tested once more with the latest changes
* committed those changes
* added a bunch of stuff to benchmark.py, machine.py and parameters.py to handle having uncalibrated and calibrated data paths and URLs
* kicked off a machine test for those changes (trying to tackle the idea of having conditionals for which stage to run on each data set at the machine class level)
* I haven't committed anything for this yet since I want to deal with any problems (expecting mainly typos) that pop up from running the test

##### 2015-03-31
* finally ran test all the way through using uncalibrated/calibrated data paths and URLs along with the addition of the execStep `__init__` parameter in the benchmark class (and all the changes that propagated to other methods)
* test looked good so I committed the changes to benchmark and machine classes
* still need to update all of the parameters.py variables so I haven't committed that yet (technically means the python_translate repo is broken right now :P )

##### 2015-04-02
* updated parameters.py to include uncal and cal DataURL/Path for each entry
* removed outFile parameter from `benchmark.benchmark` in favor of using a hard-coded file name (download_and_extract.log)
* updated documentation to match changes from including the execStep parameter and removing the outFile parameter from the benchmark class
* tried updating test_benchmark_curr_dir.py a bit (but I didn't try running it so whether it's really up to snuff is another question)

##### 2015-04-05
* worked through a few more bullets (mostly realizing things were already done)
* added conditional that checks the input dataSets in the machine class match the version of CASA that is currently running

##### 2015-04-07
* added and tested the generation of a machine information log file that is stored in each benchmark directory run by the machine class

##### 2015-04-12
* added the retrieval of the total physical memory, total number of physical cores and the CPU frequency to the machine class
* made it so that info is also written to the machine logs
* tested on both a cvpost machine (linux) and my Mac laptop
* emailed Mark Lacy to see if there were any other machine specs he would like stored

##### 2015-04-13
* switched from using `wget` to `curl` in `benchmark.downloadData`
    * tested on linux and Mac
* switched from `os.system` to `subprocess` in `benchmark.downloadData` (only spot it was used in my code)
    * this actually was a good thing in this case because it allows me to safely construct the `curl` command without having to worry about shell injection (since I have it setup to use `shell=False` when using user input)
    * all instances of subprocess used with `shell=True` (a few in machine and one in benchmark) are running on static commands that are hard-coded
    * tested on linux and Mac
* cleaned up all imports (alphabetized and removed non-helpful `from < module > import < function >` since it turns out that isn't faster)

##### 2015-04-14
* added docstrings for `__init__` methods
* also moved parameters from class docstrings there
* added list of methods to class docstrings
* I've been referring to PEP 257 for sorting these conventions out

##### 2015-04-15
* copied currently maintained benchmarking raw data from lustre onto the RAID array we use with the Macs (elric)
* my idea is to add a key/value pair to the parameters dictionaries that specifies the data paths for when benchmarking Macs so it will just point to elric rather than lustre
    * this is necessary for some benchmarking (e.g. 2012.1.00912.S) because there is no CASA guide associated with the data so it is not in the SV Science Portal location for download
* next thing is just to add those key/value pairs to parameters.py
* I need to also determine if any of those other non-sci portal data sets should be moved onto elric and create a procedure for updating their calibration and imaging scripts with new versions of CASA

##### 2015-04-16
* added Mac RAID array (elric) specific entries to the parameters.py dicts
* added a conditional to machine module to use those entries if the machine does not have lustre access and is running Mac OS
* added a more conventional docstring to parameters.py
* added the method `removeTarDir` to benchmark class and a call to it in machine class when cleanUp is True
* went through benchmark and machine classes removing uncal and cal distinction
    * didn't commit it yet
    * running a machine test of it now with each step option
    * this is actually testing lots of changes I've made since it's been a while since I've run the code
    * this is giving `benchmark.removeTarDir` a test for sure
    * test was successful on linux but not on Mac
    * revealed a shortcoming in the parameters.py for data sets that only have the scripts on lustre (I will probably need another key/value pair to contain the Mac location for those)

##### 2015-04-20
* did serious restructure of dictionaries in parameters.py
* propagated the changes to machine module
    * pushed these changes because it makes it easier to test on Mac
* added scriptsSources keyword for machine init method
    * added that to the README
* need to do multiple data set test on linux and Mac to make sure these changes are good
    * started test on linux
        * this was successful
    * started test on Mac
        * this was successful

##### 2015-05-01
* read over the README to make sure everything is up to date
    * updated some stuff in the benchmark/machine workflow
    * updated the examples
    * added some information about what to do when a new version of CASA comes out and about adding a new data set to the list for benchmarking
    * removed the old README section
* updated parameters.py to point to 2012.1.00912.S in Anand's lustre area

##### 2015-05-06
* spent some time over the past few days figuring out how I can run casa over `ssh`, with `subprocess`, with -c, on Mac, on linux etc.
* things that work
    * linux bash script `ssh`'ing to casa -c on Python script on another linux machine
    * same as above but onto Mac (using swapped IPython directory from linux tarball)
    * Mac bash script `ssh`'ing to casa -c on Python script on a linux machine
    * same as above but onto a Mac (with swapped IPython)
    * linux Python script (`subprocess.call`) `ssh`'ing to casa -c to Python script on another linux machine
    * same as above but with `subprocess.check_output`
        * printing return value game normal terminal output
    * linux Python script (both `subprocess.call` and `check_output`) `ssh`'ing to casa -c to Python script on Mac (with swapped IPython)
    * Mac Python script (both `call` and `check_output`) `ssh`'ing to casa -c to Python script on linux machine
    * same as above but Mac to Mac (w/ swapped IPython)
* started working on finding the proper setup to run CASA on test_benchmark_curr_dir.py locally through subprocess on a plain Python file
    * envoked as "python local.py"
* not only testing it this way but also in the "old" style of starting CASA and running `execfile` on test_bechmark_curr_dir.py
* ran full benchmark test with both the Python file style and CASA `execfile` style
    * one parallel test with `quiet=False` and another with `True`
    * this is all to test out that the `sys.stdout.flush()` stuff I need to do to get the Python file style to work doesn't change the log contents under any condition
    * the Python file style should never have terminal output (as intended) but the `execfile` style should when `quiet=False`
    * subprocess with `quiet=False` was successful
    * execfile with `quiet=False` was successful
    * subprocess with `quiet=True` was successful
    * execfile with `quiet=True` was successful
* ran a machine test with both the subprocess style and the `execfile` style
    * also ran these with --nologger and --nogui like the old benchmarking script
    * everything looked successful in terms of the logs but the subprocess job got stuck after CASA terminated
    * there were still a few windows that popped up but I couldn't tell if they came from one, or both
* should probably do this with `quiet=False` and `True` too
* decided I don't like where machine_info.log and machine_wrapping.log are saved (currently in the benchmark working directory)
    * I think I want those in the machine working directory instead
    * fixed it
* it might be worth doing a serious comparison of the times between subprocess running and `execfile` because the execfile job finished well before the subprocess one...

##### 2015-05-11
* added a `sys.stdout.flush()` call in the `machine.writeToWrappingLog` method to see if I can get the Python file style to work
    * started a test of this fix attempt
    * running both execfile and Python file style
    * `quiet=False`
    * I think this will be the first test of changing the machine wrapping log location (and will make sure all messages print to the terminal)
    * Python file style still hung
    * machine wrapping log changes looked successful however
* added a `sys.stdout.flush()` call in the `benchmark.writeToWrappingLog` method too
    * as I looked over benchmark.py there were a lot of places where that method would run without `sys.stdout.flush()` being called and that's the most likely culprit I can think of right now, especially with `quiet=False`
    * started up a new test with that call added an all other `sys.stdout.flush()` calls, only related to the write method, commented out
    * didn't help
* had to do some rearranging of `__init__` method in machine class
    * not sure if I am really satisfied with how all the sections of that method are arranged, I would like to look through it all and make sure things are in a sensical order

##### 2015-05-13
* played with `subprocess.Popen` a bit but didn't really get anywhere fixing machine.py
* put in `os.fsync(sys.stdout.fileno())` calls after `sys.stdout.flush()` calls to see if I can get subprocess.call to return
* running test will wait until tomorrow since I'm working at home with flaky internet and no access to VNC
    * should try this with the `subprocess.call` setup I have and Popen with communicate

##### 2015-05-14
* removed `os.fsync()` calls because they don't work on `sys.stdout/in/err` directly
* running test of test_benchmark_curr_dir.py with `subprocess.call` to double-check that running benchmark directly works with subprocess
* something went wrong with that test but it's hard to say what
    * it looks like it died part of the way through running so I'm thinking it had to do with my laptop shutting down
    * unfortunately that would mean that using `screen` does not protect running the benchmarking perfectly
* tested without --nologger and --nogui (and without my comp dieing) and it was successful
* tested with --nologger and --nogui (again, comp staying happy) and it was successful
    * biggest complaint here is that plots still appeared
* I am seeing two processes running casapy.py when using subprocess...
    * I see this running test_benchmark too
* ran a benchmark test with stdout and stderr set to devnull file object
    * just to make matters more confusing, this now seems to be working almost perfectly
    * only caveat to that is I don't see the CASA version and revision info at the top of the casapy log files (it's printed somewhere in the middle...)
    * this may be working now because I've since added more `sys.stdout.flush()` calls
    * maybe the CASA version and revision were placed later in the log file because they weren't flushed before adding all of the logger output to that file's buffer, then when the logger fills the buffer the version info goes with it but for some reason as the last of it
* added `benchmark._printAndFlush` convenience method to make sure any plain print statements are followed immediately by a `sys.stdout.flush()` call
    * tested and works
* `execfile` also works with `_printAndFlush` so I committed it
* added a `_printAndFlush` method to machine class too, can't hurt at this point

##### 2015-05-17
* ran test of machine with stdout and stderr set to devnull file object instead of `subprocess.PIPE`
    * looks like it still hangs
    * I checked the ~/.casa/ipython/IPython_crash_report.txt file and it reports a IPython crash 2 seconds after the last machine benchmarking logger output
    * this usually waits for you to press return to finish closing it out so I think that's what is making it hang
* ran a test of machine like the immediately previous bullet but without --nologger and --nogui
    * I'm trying to test if execution gets out of the IPython shell mainloop call in casapy.py; if the logger gets killed then I know the mainloop finishes and if it doesn't then I know that's where the execution gets stuck
    * the logger went away on its own (everything but a couple viewer windows) so it looks like it makes it out of the `mainloop` call
* testing has been slow going because of my home internet destroying a lot of jobs midway through

##### 2015-05-18
* ran test of test_machine_curr_dir.py calling `matplotlib.use('Agg')` in my ~/.casa/prelude.py file
    * this is an attempt to avoid IPython crashing at the very end causing the script to hang since it looks like it was a tkagg thing that was having problems
    * ran with --nologger and --nogui and I'm actually not seeing any plots or viewers appearing :)
    * the process still hung but the IPython crash traceback was empty (that's helpful)
* ran a test without --nologger and --nogui to see if I can get to the bottom of what's happening because there's obviously no information in the IPython crash log
    * this finished without hanging!
    * I need to go through and check the results to make sure everything worked as it should have
    * this is a bit puzzling (and aggrevating)
* I really need to run with `cleanup=False` to make sure plots and images are created properly

##### 2015-05-20
* ran a test using 'Agg' and --nologger just to see if I can cut that nusance out when running on multiple machines
    * also ran with `cleanup=False` so I can check the results
    * no plots or viewers appeared
    * images and logs appear to be correct so I think it was successful
* need to test this on Mac
* next will be testing over ssh
* need to figure out how to deal with prelude.py
    * safest would probably be to copy normal file to a backup, make a new file setting to 'Agg', run benchmarks, remove temporary prelude file and rename original
    * can take advantage of linux machines all sharing the same prelude.py file over the filer
    * Mac benchmarking will need to have the file changed on the remote machine because it does not use shared home directory
* need to switch to using `subprocess.Popen` so each process can be kicked off without waiting for them to finish
    * this will require some planning on how to get this to work how I want it

##### 2015-05-21
* realized some amount of my tests had been using a normal text file on lustre instead of devnull for the unwanted terminal output
    * I will need to scrutinize the next few tests
* ran a machine test like the previous one but with devnull set properly
    * just want to check things are right with that before moving on
    * everything looks like it should so fixing that devnull file typo is all set
* added prelude.py swapping so matplotlib is set to Agg for benchmarking in my testing script local.py
    * this setup currently only accomodates linux machines that share my home directory over the filer
    * debugged and good to go as advertised
* ran a machine test using `subprocess.Popen`
    * successful
* looks like I can detach the screen session now without crashing the benchmark
    * now I can run stuff overnight
* I'm realizing that my prelude.py solution makes it so your CASA setup files are altered until the benchmarking is done which is not good
    * need to come up with a way to switch it back as soon as possible and best case would be also reporting that benchmarking is running but your prelude.py is back to normal
    * maybe there's an alternative that does not require file shuffling

##### 2015-05-22
* ran local machine test with `shell=True` (inputting command as one long string)
    * successful
    * if I want to run ssh and then CASA in one Popen call I need to use `shell=True`
    * idea below for prelude.py handling also necessitates this style
* here's my new idea for dealing with prelude.py
    * in the subprocess call, include a command to add a benchmarking variable
    * in prelude.py, have a conditional that checks that the environment variables include that benchmarking variable (just like how I have set up for pipeline with SCIPIPE_HEURISTICS)
    * if it does then it will do the `matplotlib.use('Agg')` call
    * can have the top-level script add the lines that do the above to prelude.py automatically
        * will have conditionals for checking if it's already there
        * need to alter the prelude file non-destructively
        * this cuts down on install and setup junk the user has to fiddle with
* ran test of top_level.py with the export DA_BENCH stuff plus the new prelude handling
    * successful
* added top_level.py and remote_machine_worker.py to the repo
    * top_level was my local.py testing script for getting subprocess working
    * remote_machine_worker was test_machine_curr_dir.py
* put together above prelude.py modifying code in top_level.py (now in repo)
    * debugged and good to go for linux machines on the home directory filer
    * committed this
* need to think about how this all would work running on Mac going to all other machines...

##### 2015-05-23
* some musings on the benchmarking module setup and how the repo will work
    * everything in benchmark and machine would be folded into a single module (but not necessarily a single file; maybe but I don't know)
    * call the whole thing something like DA_benchmark
    * put it all into a directory with an __ init __.py file
    * that directory would be a sub-directory of the repo
    * all of the previously existing, general, stuff would remain in the main repo directory (i.e. extractCASAscript.py, casa_call.py, readcol.py)
* setup passwordless ssh for my NRAO accounts; why didn't I do that when I started the job? :'(
    * this is now a requisite for running top_level.py for remote machines
* ran a test of top_level.py from perseus on cvpost035 testing ssh
    * looks successful overall but there are some logging problems
    * the very first extraction log has the CASA startup terminal junk in it
    * I did not delete this test so it needs a thorough review of all of the files and I need to get to the bottom of why that extraction log has extra stuff in it
* set quiet=True in remote_machine_worker.py as it should be from now on

##### 2015-05-25
* started investigating the results of my last machine top_level.py run
    * seeing the CASA startup text in the extract script log seems to have to do with running `extractCASAscript.listTasks` in `benchmark.__init__`
    * we capture its output with stdout and apparently the buffer isn't empty before it is switched over for that function
    * added a `sys.stdout.flush()` call before switching stdout and stderr for listTasks
    * unfortunately this necessitates testing benchmark and machine with execfile
    * everything else seems to be O.K. but when I when I re-test the ssh top_level code I need to go over everything carefully again
* went to run tests of benchmark and machine with `execfile` but they failed because I detached the screen sessions when they wanted to display plots and viewers
    * I'll try it tomorrow

##### 2015-05-26
* ran `execfile` test of test_benchmark_curr_dir.py
    * successful
* ran `execfile` test of test_machine_curr_dir.py
    * successful
* ran remote machine test with top_level.py again
    * perseus to cvpost048
    * fixed CASA startup info appearing in script extract log
    * successful

##### 2015-05-27
* made it so machine_wrapping.log and machine_info.log are now named with the hostname that is running the benchmark
    * e.g. cvpost048_machine_wrapping.log and cvpost048_machine_info.log
* ran a top_level.py test with two remote machines (in parallel!)
    * at a glance things looked successful but the CASA instance on the 2nd machine didn't terminate causing top_level.py to just sit
    * this is done like so:

>     hosts = ['cvpost048', 'cvpost064']
>     procs = list()
>     for host in hosts:
>         procs.append(subprocess.Popen(cmdBeg+host+cmdEnd, shell=True, \
>                                       stdout=devnull, stderr=devnull))
>     for i in range(len(procs)):
>         procs[i].wait()

* my guess is that something in the 2nd machine's CASA instance crashed (perhaps IPython) and it's waiting for the user to press return
    * could be that starting two CASA instance so quickly where they will create casapy.log files in the same directory could cause problems
    * added a check for casapy.log to disappear before the next subprocess is started
* ran another two-machine top_level.py test
    * same problem (but with the opposite machine)
    * oddly enough, the first machine in my list to run had later timestamps on the casapy and ipython log files
* I'm thinking that since I immediately checked for /users/nbrunett/casapy.log that it wasn't created that quickly
    * added a `time.sleep(10)` call **before** checking that files exists
* ran yet another two-machine top_level.py test
    * this was successful!

##### 2015-05-28
* did some thinking about top_level.py and possibly making it a new class
    * decided against it
    * pros would be
        * could help maintainability
    * cons would be
        * more overhead to develop
        * I don't really see this being used for anything else (i.e. would be an inflexible class)
        * would require another wrapper on top of that
* worked on prelude.py modification portion of top_level.py
    * I think things are how they should be for benchmarking linux and Mac and for running top_level.py on linux and Mac
    * still needs to be thoroughly tested though
* added `setupDevNull` function since setting stdout/err to devnull and putting them back will be done repeatedly in this script
* added section to write script that will run over ssh on remote machines
    * not general at all
    * will have all of the input benchmarking itinerary populate it when I get that working
* added a list of tasks I could think of that top_level.py will do when done to the top of the file
* in the back of my mind I've been mulling over a GUI that this could use to get the itinerary from the user
    * could be very strict (i.e. step 1: pick machines, step 2: pick data sets, step 3: pick exec steps, step 4: pick N iterations...)
    * could disallow shell-injection potential in the subprocess call that starts CASA over ssh...

##### 2015-06-06
* created itinerary.py to hold a dictionary that will specify all of the data sets, hosts, steps, etc. to be run in benchmarking
* began setting up using itinerary.py in top_leve.py
    * put in the import and tons of checks to try to properly constrain the values that people put into itinerary.py
    * put in checks to make sure inputs in itinerary.py are consistent with what is possible from the parameters.py info
* tested all of the checks

##### 2015-06-08
* made it so remote machine file is generated from the itinerary
    * tested
* added check in top_level to see if workDir exists on the remote machine
    * tested
* fixed scriptsSources typo in itinerary.py
* added cloning the repo to the remote machine with a check to make sure it doesn't exist before doing so
    * tested
* a big thing when I'm done doing this piece-meal developing of each step will be to merge all of these for loops that run over the benchmarking host list
* added `scp`'ing remote machine script to remote machine
    * tested
* added removal of remote repo and remote machine script
    * tested

##### 2015-06-10
* added a couple lines top top_level.py that add a trailing / to workDir if there isn't one already
* generalized the section that starts CASA over ssh using the itinerary variables
    * untested so far
* added section to remove remote casapy and ipython .log files
    * untested so far

##### 2015-06-11
* started a real benchmarking test on a couple cvpost nodes for the first time in a while
    * this contains almost all of the steps to be included in top_level.py
    * this was successful
* it appears that there may be a problem with the way things are set up for generating the remote machine script if you are running python on top_level.py from within the workDir
* had to cherry-pick the commit jmalone made to extractCASAscript.py `5e0574c`

##### 2015-06-16
* automated adding the `scriptDir` in the remote machine script
* tried a workaround for the part of top_level.py that starts the benchmarking code on each machine to be able to use `shell=False` in `subprocess.Popen()`
    * tested this on the cvpost machines
    * couldn't get it to work and since it wasn't broken to begin with and the formation of the `shell=True` command is protected behind a bunch of logic I think we're safe

##### 2015-06-17
* cleaned up header in top_level.py
* added formal documentation to top of top_level.py
* added docstring to `top_level.setupDevNull`
* formalized documentation at the top of itinerary.py
* fixed up the header docs in parameters.py a little

##### 2015-06-21
* added some status `print` statements to top_level.py
* found and fixed the problem with executing top_level.py from the `workDir` (see notes entry on 2015-06-11)
    * it was simply because as each script was generated the "local" copy was also deleted
    * fixed by making a single working_remote_script.py file that is generated for each host, truncated at each iteration, `scp`'d over to the correct file name and then only removed once all remote machine scripts are done being created

##### 2015-06-22
* changed README to explain how to do benchmarking with top_level.py
* changed top_level.py to run_benchmarks.py and updated all references to that name
* removed remote_machine_worker.py and removed all references to it
* did some rearranging of the python_translate To Do wiki page
* removed `scriptDir` from `benchmark` and `machine` classes
    * if someone is using either class then they have Python pointed at the directory that holds the source code, and if that directory does not contain the entire package that is their problem
* noticed that they switched to CASA 4.4.0 on the cluster so I will need to do that update before I can do any further testing

##### 2015-06-23
* started looking into updating parameters.py for the new version of CASA (4.4.0) but the CASA guides haven't even been released for that version
* decided to just hack parameters.py in my lustre copy so that I could run the `scriptDir` test I wanted to yesterday
    * this meant changing the last two numbers from 43 to 44 for the 2012.1.00912.S and NGC data sets
    * also had to change the lustre copy of itinerary.py to say the 44 data sets
* started benchmark test with 2 cvpost nodes running a couple data sets to test the removal of `scriptDir`
    * first try looked successful in terms of the benchmarking but none of the file and directory cleanup at the end of run_benchmarks.py was done
    * looks like it was because my ssh connection terminated because of the my flaky home internet and that screwed up the `ssh-agent` so the last couple commands (over `ssh`) were waiting for my password
    * I didn't notice the password prompt at first
    * I'm going to call this test a success
* I think I'm understanding why `extractCASAscript.listCASATasks` is showing tasks not included in the module and some not in CASA
    * at the time of running in `benchmark.__init__` the variable `extractCASAscript.casa_tasks` is just the old list that is stored in the source file so there are discrepencies with the current version of CASA
    * this is only the case for the first data set run because I update `extractCASAscript.casa_tasks` when I run it that first time so for the following data sets it is identical to the current CASA's task list
    * it is also the case for each iteration of the first data set (typically) because the `machine` class tries to reuse logs etc. when there are multiple iterations, and the `extractCASAscript` log file is one that is copied between iterations
    * there is no utility in knowing what the difference is between whatever arbitrary task list is stored in the `extractCASAscript` source file so I've changed `benchmark.__init__` to run `extractCASAscript.listCASATasks` twice and to ignore the output from the first run
    * ultimately, it is not useful to log the output of the second execution of `extractCASAscript.listCASATasks` but I'll keep it for the possible sake of familiarity/completeness
* ran the same test as above to see if my changes helped
     * this was successful
     * some viewer windows appeared which hasn't happened in a while since I set the `--nogui` and `'Agg'` stuff; maybe because it's 4.4.0? >:(