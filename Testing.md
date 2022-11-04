Constantly testing your code after new implementations or refactorizations is very important for the following reasons:
* By testing all functionalities of the framework, releases of the main branch have certainty of working as expected
* By testing you can easily check if the current functionalities in  `f3dasm` are still working
* By testing your code you can find bugs more easily and they will appear earlier in the development process

## Tools
The main testing tool used in the `f3dasm` framework is [pytest](https://docs.pytest.org/en/7.2.x/) with some added functionalities/packages:
* [`pytest-cov`](https://pytest-cov.readthedocs.io/en/latest/), an extension of pytest which reports the code coverage of your tests
* [`hypothesis`](https://hypothesis.readthedocs.io/en/latest/), a tool for property-based testing. Great video on that [here](https://www.youtube.com/watch?v=mkgd9iOiICc&t=328s)

These package are automatically installed when you install `f3dasm`.

## How to run tests

First make sure that you have activated the correct environment! Tests are run in various ways:
* by navigating to the `f3dasm` repository and calling `pytest` in terminal. This will run all the tests in the `/tests/` folder
* by running a group of tests, e.g. `pytest -v -s -m smoke`. This will run all the tests that are marked with the 'smoke' tag.
* by executing a command of the make-file: `make test-smoke` is equivalent to `pytest -v -s -m smoke`.

When the tests are finished, a summary shows the number of tests that are passed/failed.
When pushing a commit to GitHub, all tests are automatically run with `tox` to ensure working functionality. 

## How to make tests
It is a good habit to make a test of your new functionality right after you have created it. I'll demonstrate you will make new Python tests file:

1. Create a new `.py` file in the `/tests/` folder. The Python file should start with 'test_'
2. Copy the following code as a stub:
```python
import pytest

def test_example():
	pass

if __name__ == "__main__": # pragma: no cover
	pytest.main()
```
3. Create a function without any arguments and put the code you want to test here

You can run the single test by calling `pytest ./tests/path_to_test_script.py::` 

## Marks
When you run `pytest`, all the tests in the `/tests/` folder will be run. You can add a mark to a testfile to give it its own category, e.g. `pytestmark = pytest.mark.smoke`. Put this line at the top of your script.

## Fixtures
If you have to create complicated data structures before you can actually test some behaviour, it is ueful to create fixtures of this data to be reused. More on that can be found [here](https://www.tutorialspoint.com/pytest/pytest_fixtures.htm)

```python
import pytest

@pytest.fixture
def itemlist():
	return ['apple','orange', 'banana']

def test_length_of_list(itemlist):
	itemlist.append('grapefruit')
	assert len(itemlist) == 4
```


## Parametrize
If you want to tests behaviour for lots of different combinations, you might want to parametrize certain variables.

``` python
import pytest

@pytest.mark.parametrize("num, output",[(1,11),(2,22),(3,35),(4,44)])
def test_multiplication_11(num, output):
   assert 11*num == output
```

## Good practice
