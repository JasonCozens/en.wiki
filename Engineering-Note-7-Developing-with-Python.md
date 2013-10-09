## Learning Through Unit Testing

The traditional way to learn a programming language is through the type and debug method.

* Open a text document.
* Enter some text.
* (Compile and) run the file
* Inspect the output
* Repeat

## import unittest

This is a quick introduction to unit testing in python.

```python
import unittest

class ExampleTest(unittest.TestCase):

    def test_pass(self):
        self.assertEqual(0, 0)

    def test_fail(self):
        self.assertEqual(0, 0)

if __name__ == "__main__":
    TextTestRunner(verbosity = 2).run(alltests())
```

```bash
$ run_tests.py
```

## Dependency Injection

* PEAK
* Spring python