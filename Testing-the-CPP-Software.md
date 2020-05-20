# Testing framework

The current C++ modules use [Google's C++ Testing Framework](https://github.com/google/googletest). See [home](https://github.com/project-rakan/rakan/wiki) to obtain the googletest submodule.

# Running the tests

First, make sure Rakan builds successfully ([build guide](https://github.com/project-rakan/rakan/wiki/Building-the-Backend)). Then, in the `cRakan/build` directory, run `./tst/rakan_tst`.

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

# Interacting with external systems

The C++ module should not interact with outside sources. As described in the API, this module should be completely shielded from external systems because it is wrapped by a Python engine. Thus, if you find the need to access external information, either re-consider your implementation or visit the Python wrapper.

# Adding new tests

The GTest framework is very easy to use. It clearly distinguishes between the testing module and the testing method, and has minimal setup. For example, here is a method signature in `test_graph.cc`:

```TEST(Test_Graph, TestConstructor)```

To add a test, simply add a `TEST(...)` method in the respective file that includes GTest. The first argument to the test method is the module in which the test belongs in. The above test belongs in the `Test_Graph` module, which encompasses many other unit tests that test the `Graph` class. In the testing outputs, all tests in the same module will be grouped together (see this [page](https://github.com/project-rakan/rakan/wiki/How-to-test-the-C---software) for an example output). The second argument to the test method is the test name itself. The above test clearly show that it is testing the constructor in the `Graph` class.

# Naming conventions/patterns

The C++ unit tests follow Google's naming conventions. All testing methods must be prepended the `Test` prefix followed by a descriptive name. All words must be capitalized (i.e. camel-casing and underscores are discouraged). For example, `TestNoArgConstructor` is considered good practice, while `testNoArgConstructor` is considered bad practice.