Unit testing with [pytest](https://docs.pytest.org/en/latest/):
+ Install pytest with `pip install -r requirements-dev.txt`
+ Type `pytest` in a terminal at the cloned repository.
+ Tests are based on the open dataset in the folder 
[test_data](https://github.com/SebastianoF/bruker2nifti/tree/master/test_data).
+ [Bruker2nifti_qa](https://gitlab.com/naveau/bruker2nifti_qa/tree/master) provides more Bruker raw data for further experiments (thanks to Mikaël Naveau).
+ To get the coverage, please run:
```
pip install pytest-cov
pip install coverage
pip install coverage-badge
```
Followed by:
```
pytest --cov --cov-report html
coverage html  # optional to create the coverage report
xdg-open htmlcov/index.html  # optional to open the coverage report - simply `open` on mac
coverage-badge -f -o coverage.svg  # optional to update the coverage badge
```