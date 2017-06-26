## Expected workflow

* Before the contest, open New Contest dialog, paste the link and enter start time to schedule the parsing.
* If contest parsing isn't supported for the platform, click CHelper [Chrome extension](https://chrome.google.com/webstore/detail/chelper-extension/eicjndbmlajfjdhephbcjdeegmmoadip) icon on the problem page (or use New Problem dialog, but the extension works in more cases).
* Open the generated project in your IDE. It's inside the `Project` directory by default.
* Write the solution.
* Run the problem target in Release (or RelWithDegInfo) mode to see the results on samples.
* In case the solution doesn't pass the tests:
    - you can write debug output to `std::cout` and it should be shown in the console;
    - switch to Debug mode and debug the solution on samples. If you want to run on the specific sample, you can move it to the top in the interface, or mark other samples as skipped.
* In case you want to add more test cases, either use the interface or create the files in the problem directory, they will be added automatically.
* Once the solution is ready, submit `submission.cpp` from the project root directory. It was created in the background during the last launch and contains the inlined code from your library. [Caide code inliner](https://github.com/slycelote/caide-cpp-inliner) also removes unused code, and it's possible for it to remove something that is actually used. You can check that by compiling the `submission` target, and in case something went wrong, create an issue on GitHub and submit `Project/caide/inline.cpp` file instead - it contains all the inlined code. It may be too large though depending on what you included. It's highly advised to make sure the inliner works with your library before using it on the live contest.

## Google Code Jam and Facebook Hacker Cup

In some competitions, you need to produce the output locally and submit it. After you download the input to the problem directory, it will be added automatically to the list of tests, so you can simply run the solution again. Just make sure the input file has the correct extension, as configured in `ACHelper.xml`. If you're solving the large input, mark the small one as skipped to avoid wasting time on it.

Since you don't have any time limit except for the limit to submit the output, make sure to set problem time limit appropriately large. Otherwise, the solution may be terminated abruptly.

Another feature is useful when you have small and large inputs. Suppose you solved the small one with some slow solution, and you're working on a faster one for large. You can mark the small test as solved in the interface, then your new solution will be checked against the results of the correct slow solution on that test.