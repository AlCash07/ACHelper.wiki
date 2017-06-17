Only the essential steps are listed below. Consult other pages for more detailed information.

## Downloads
The latest version can be found on the [releases page](https://github.com/AlCash07/ACHelper/releases).

Download ACHelper.jar along with the source code. You'll need to copy the following files from the source code to the contest directory:
- ACHelper.xml - configuration file;
- scripts for your operating system and templates for your programming language (scripts and templates folders).

Download testlib.h and put it in the templates directory.

Install [CMake](https://cmake.org/) in case you didn't already.

## Configuration files
1. ACHelper.xml, the main configuration file:
- default values should work for most options;
- make sure the paths to scripts and templates at the end are correct;
- replace cmake command with the full path to cmake executable (or let me know how to avoid this).
2. scripts/unix/project.sh, the script to generate the project
- replace cmake command as above;
- set the [generator](https://cmake.org/cmake/help/v3.0/manual/cmake-generators.7.html) of your choice in project.sh.
3. templates/cpp/CMakeScripts.txt, 
4. templates/cpp/CMakeLists.txt, 