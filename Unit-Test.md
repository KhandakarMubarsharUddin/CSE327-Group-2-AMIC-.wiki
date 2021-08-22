# unittest — Unit testing framework

[Python Unit Test Module](https://docs.python.org/3/library/unittest.html)

## Overview
The `unittest` unit testing framework was originally inspired by **JUnit** and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, `unittest` supports some important concepts in an object-oriented way:
## Test Fixture
A `test fixture` represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.

## Test Case
A `test case` is the individual unit of testing. It checks for a specific response to a particular set of inputs. `unittest` provides a base class, TestCase, which may be used to create new test cases.

## Test Suite
A `test suite` is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.

## Test Runner
A `test runner` is a component that orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

### Basic Example
```
import unittest

class TestStringMethods(unittest.TestCase):

    def test_upper(self):
        self.assertEqual('cse'.upper(), 'CSE')

    def test_isupper(self):
        self.assertTrue('CSE'.isupper())
        self.assertFalse('Mushfique Anwar'.isupper())

    def test_split(self):
        str = 'Sofrware Engineering'
        self.assertEqual(str.split(), ['Sofrware', 'Engineering'])
        # check that str.split fails when the separator is not a string
        with self.assertRaises(TypeError):
            str.split(2)

if __name__ == '__main__':
    unittest.main()
```

## Usage
* Import unittest
* Test name must start with test_
* From terminal run command: python file_name.py

### Testing

```
def area_of_rectangle(l, w):
    if l < 1:
        raise ValueError('Length must be greater than ZERO!')
    if w < 1:
        raise ValueError('Width must be greater than ZERO!')
    return l * w


def perimeter_of_rectangle(l, w):
    if l < 1:
        raise ValueError('Length must be greater than ZERO!')
    if w < 1:
        raise ValueError('Width must be greater than ZERO!')
    return 2 * (l + w)

```

### Test Class
```
import unittest
import Rectangle


class TestRectangle(unittest.TestCase):

    def test_area_of_rectangle(self):
        self.assertEqual(Rectangle.area_of_rectangle(5, 8), 40)
        self.assertEqual(Rectangle.area_of_rectangle(7, 4), 28)

    def test_perimeter_of_rectangle(self):
        self.assertEqual(Rectangle.perimeter_of_rectangle(4, 8), 24)
        self.assertEqual(Rectangle.perimeter_of_rectangle(5, 5), 20)


if __name__ == '__main__':
    unittest.main()

```
