
## Using the graphical user interface

Double click on *run_setupper_MAC* if on MAC or *run_setupper_LINUX* if on Linux.
Wait for the creation of the virtualenvironment and the launcher.
Double click on *OpenGUIbru2nii*.

## Alternative route: CLI

Add the root folder to your PYTHONPATH.
Open a terminal, with a python with pip installed (if you have no pip install python 2.7 from the official website, if you use anaconda install the libraries listed in requirements.txt with conda):
```
cd folder_where_you_downloaded_the_code
python pip install -r requirements.txt
python parsers/bruker2nii.py -h
```
This command line should provide you the help for bruker2nifti.
Follow its instruction to do a conversion. You may ends up in writing something like:
```
python parsers/bruker2nii.py -i /Users/me/tst/2 -o /Users/me/tmp -study_name a_study
```
