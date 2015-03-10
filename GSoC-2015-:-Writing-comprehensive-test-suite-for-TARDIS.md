## About me
## About project

TARDIS is a Monte Carlo radiative-transfer spectral synthesis code for 1D models of supernova ejecta. It is designed for rapid spectral modelling of supernovae.

## What needs to be done
### scope of the project
* Writing tests for code in C -  This includes all the C code in montecarlo and its cython wrappers and randomkit. Some of them have python wrappers to call from a python code but most of the code is un-warpped and Vytautas and I din't seem to find it a good idea to write the tests with wrappers since the code base will be filled with boiler plate code that was created just as a glue to test stuff. A rather better was to just follow the conventional way of writing the tests in C in a way that would incorporate them to be called by pytest easily by `python test` or `py.test`
* Writing I/O tests - Since TARDIS is a software that relys on high data inputs unlike a simple mathematical software like wolfram alpha or sage, it requires its input to be given by files of different formats and hence we have a huge code base just dedicated to I/O. Most of the code is untested especially the `model_reader` and utilities. The other modules that were tested were not complete and still require fillings and details like the calluculation of inner and outer boundary indeces. Writing the tests for them requires through understanding of how the software is supposed to work and its output formats. 
* Improving a bit more of I/O - A much better scope for this would be to incorporate more I/O methods and to make the existing methods to play nicer. With more code flowing in, it might make things harder.
* writing doctests - A small (week) part of my GSoC timeline is dedicated to just writing doctests and configuring pytest to work with them. This is required since people developing the software can have a quick look at it and understand how it works. This is a highly tedious and monotonous job but requires a good understanding of every module written so far, after this is done developers can follow the convention of adding tests and doctests for every module they write.
* (probably) Code refactoring - We currently have a huge code base with all modules cluttered. It will take a lot of my gsoc time(2 weeks ) to refactor the existing code and make it modular.

## How it will be done
### Entry Points
issues #249, #187, #166, #155, #195, #235, #213, #246, #187
### Timeline
**community bonding**

**coding period**
* week 1(May 25 - June 1):
* week 2(June 2 - June 9):
* week 3(June 10 - June 17):
* week 4(June 18 - June 25):
* week 6(June 26 - July 3):
* week 7(July 4 - July 11):
* week 8(July 12 - July 19):
* week 9(July 20 - July 27):
* week 10(July 27 - Aug 4):
* week 11(Aug 5 - Aug 12):
* week 12(Aug 13 - Aug 20):
* week 13(Aug 21 - Aug 28):

**Off season**

## why me
## Conclusion
## References