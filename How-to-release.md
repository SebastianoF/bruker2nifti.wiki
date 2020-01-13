Memorandum. If you want to have access to make releases via PYPI (and if you have already contributed to this repo significantly), please drop me an email.

0. check everything works, and that all is ready to be released
1. update version number under `__init__.py`
2. commit the update with commit message `new release v<Major.Minor.Patch>`
3. with `~/.pypirc` properly set up run 
```
python setup.py sdist upload
python setup.py bdist_wheel upload
```
4. Add a release tag:
```
git tag -a v<Major.Minor.Patch>` -m "short and meaningful message"
git push origin --tags
```
5. Add on the release page a comment related to the new tag, with what have been done between one version and the other.