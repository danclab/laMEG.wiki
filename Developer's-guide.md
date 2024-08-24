* Install the dependencies in `dev_requirements.txt`
```
pip install -r dev_requirements.txt
```

* Before pushing any changes:
1. Run pylint and correct any errors (from the base laMEG directory):
```
pylint --rcfile=./.pylintrc $(git ls-files '*.py')
```

2. Run pytest and make sure all unit tests pass (from the base laMEG directory):
```
python -m pytest
```