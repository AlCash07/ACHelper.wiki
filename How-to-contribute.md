If you'd like to commit your changes, create a pull request from a fork: [instruction](https://help.github.com/articles/creating-a-pull-request-from-a-fork/)

To compile the application itself, use IntelliJ IDEA. However, the templates for programming languages are independent and probably don't require any changes in the application.

## Problem parsers

I use [CHelper](https://github.com/EgorKulikov/idea-chelper) parsers. They have some plugin-specific features and dependencies, which forced me to include 10Mb IntelliJ IDEA library. On the other hand, they don't support problem parsing from a link, time limit extraction, and memory limit is put into some java flag instead of a separate field. It would be very useful to extract parsers into a standalone library with a more generic interface.

Also, some platforms don't seem to work for me or work only using Chrome extension: [the full list](https://github.com/AlCash07/ACHelper/blob/master/TestLinks.txt).

## Windows support

I've spent too much time writing this tool already, so I'm not going to add Windows support myself. However, it shouldn't be hard to do. Obvious places that require fixes are:
* [scripts](https://github.com/AlCash07/ACHelper/tree/master/scripts), `launcher.sh` being used to launch code inliner in the background after the build;
* [tester.cpp](https://github.com/AlCash07/ACHelper/blob/master/templates/cpp/tester.cpp), because I use fork there;
* CMake templates [CMakeLists.txt](https://github.com/AlCash07/ACHelper/blob/master/templates/cpp/CMakeLists.txt) and [CMakeScripts.txt](https://github.com/AlCash07/ACHelper/blob/master/templates/cpp/CMakeScripts.txt) use `g++`, probably other fixes are also required.

## Other languages support

The tool itself isn't specific to any language, but I implemented templates only for C++. Other languages can be added, maybe not even using CMake for the project generation.