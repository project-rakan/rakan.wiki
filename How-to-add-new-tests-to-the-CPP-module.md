# Adding new tests

The GTest framework is very easy to use. It clearly distinguishes between the testing module and the testing method, and has minimal setup. For example, here is a method signature in `test_graph.cc`:

```TEST(Test_Graph, TestConstructor)```

To add a test, simply add a `TEST(...)` method in the respective file that includes GTest. The first argument to the test method is the module in which the test belongs in. The above test belongs in the `Test_Graph` module, which encompasses many other unit tests that test the `Graph` class. In the testing outputs, all tests in the same module will be grouped together (see this [page](https://github.com/project-rakan/rakan/wiki/How-to-test-the-C---software) for an example output). The second argument to the test method is the test name itself. The above test clearly show that it is testing the constructor in the `Graph` class.

# Naming conventions/patterns

The C++ unit tests follow Google's naming conventions. All testing methods must be prepended the `Test` prefix followed by a descriptive name. All words must be capitalized (i.e. camel-casing and underscores are discouraged). For example, `TestNoArgConstructor` is considered good practice, while `testNoArgConstructor` is considered bad practice.