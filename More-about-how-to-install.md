## Installation instructions <a name="instructions"></a>

+ The released version can be installed with pip via 
```
pip install bruker2nifti
```


+ To install the current development version ([virtualenvironment](http://docs.python-guide.org/en/latest/dev/virtualenvs/) suggested), clone the git repository, install the Python requirements via pip
```
git clone https://github.com/SebastianoF/bruker2nifti.git
cd bruker2nifti-master
python setup.py bdist_wheel  # do not use sdist due to clash with git versioning query.
cd ../
pip install bruker2nifti/dist/bruker2nifti-XX.whl
```
where XX is the latest version downloaded.

+ To install it in development mode, enabling quick modifications.
```
git clone https://github.com/SebastianoF/bruker2nifti.git
cd bruker2nifti-master
pip install -e .
```
+ To verify that it has been installed in your libraries, see the list of libraries installed:
```
pip list
```
+ To verify that that it works:
```    
python
>>> import bruker2nifti
```

+ To uninstall:
```
pip uninstall bruker2nifti
```
To delete the library in the virtualenv in case something really wrong happen (should not, just in case...) and pip uninstall will not be able to work correctly:
```
sudo rm -rf /path_to_site_packages_in_virtualenv/site-packages/bruker2nifti*
```