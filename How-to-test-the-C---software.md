# Testing framework

The current C++ modules use [Google's C++ Testing Framework](https://github.com/google/googletest). See doc for guide on how to obtain GTest as a submodule.

# Running the tests

First, make sure Rakan builds successfully (guide here). Then, in the `cRakan/build` directory, run `./tst/rakan_tst`.

# Testing output

The tests should output a similar format as such:

```
Running Rakan test_suite:
[==========] Running 9 tests from 2 test suites.
[----------] Global test environment set-up.
[----------] 3 tests from Test_Graph
[ RUN      ] Test_Graph.TestConstructor
[       OK ] Test_Graph.TestConstructor (0 ms)
[ RUN      ] Test_Graph.TestAddSimple
[       OK ] Test_Graph.TestAddSimple (0 ms)
[ RUN      ] Test_Graph.TestAddMultiple
[       OK ] Test_Graph.TestAddMultiple (0 ms)
[----------] 3 tests from Test_Graph (0 ms total)

[----------] 6 tests from Test_Node
[ RUN      ] Test_Node.TestNodeCreation
[       OK ] Test_Node.TestNodeCreation (0 ms)
[ RUN      ] Test_Node.TestOneNeighbor
[       OK ] Test_Node.TestOneNeighbor (0 ms)
[ RUN      ] Test_Node.TestManyNeighbors
[       OK ] Test_Node.TestManyNeighbors (0 ms)
[ RUN      ] Test_Node.TestNoNeighbors
[       OK ] Test_Node.TestNoNeighbors (0 ms)
[ RUN      ] Test_Node.TestAddNeighbors
[       OK ] Test_Node.TestAddNeighbors (0 ms)
[ RUN      ] Test_Node.TestSetPop
[       OK ] Test_Node.TestSetPop (0 ms)
[----------] 6 tests from Test_Node (0 ms total)

[----------] Global test environment tear-down
[==========] 9 tests from 2 test suites ran. (1 ms total)
[  PASSED  ] 9 tests.
```

# Accessing data sources/Interacting with external systems

The C++ module should not interact with outside sources. As described in the API, this module should be completely shielded from external systems because it is wrapped by a Python engine. Thus, if you find the need to access external information, either re-consider your implementation or visit the Python wrapper.