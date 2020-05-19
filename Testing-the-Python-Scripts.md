# How to Test The Python Scripts
[Build and load the docker container](https://github.com/project-rakan/rakan/wiki/Building-the-Backend)
Once in the docker container, run the command `make build`
The command `make test` will run all tests for the entire repo, including the Python scripts.

# How To Add Python Tests
Python tests can be added into the `rakan/tests/` directory.
Our tests make use of the [unittest library](https://docs.python.org/3/library/unittest.html) and TestCase structure.

Below is a small example of how one might test the python wrapper scripts
```
# ExamplePythonTest.py
import unittest

# Basic example test case
class ExampleTestCase1(unittest.TestCase):
  def setUp(self):
    self.attribute = "testMe"

  def testExampleAttribute(self):
    self.assertEqual(self.attribute, "testMe")

# Example for testing the Cython wrapper
class ExampleTestCase2(unittest.TestCase):
  def setUp(self):
    from cRakan import Runner
    self.item_class = Runner

  def testAddNode(self):
    self.assertTrue(hasattr(self.item_class, "addNode"))
    item = self.item_class()
    self.assertEqual(item.nodeCount(), 0) # nodeCount() method for example only
    item.addNode(1, 2, 3, 4, 5)
    self.assertEqual(item.nodeCount(), 1)
```