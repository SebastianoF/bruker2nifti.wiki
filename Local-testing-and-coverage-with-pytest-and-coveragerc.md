To run the test, `pip install pytest-cov`, `pip install coverage` and `pip install coverage-badge`
followed by:
```bash
pytest --cov --cov-report html
coverage html
open htmlcov/index.html
coverage-badge -f -o coverage.svg  # optional to update the coverage badge
```