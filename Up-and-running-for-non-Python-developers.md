
## Using the graphical user interface

Download the code as a .zip from the green button *clone or download* at [this](https://github.com/SebastianoF/bruker2nifti) link. Unzip and move it in its definitive location on the system. 

Open the folder *GUI* and double click on *run_setupper_MAC* if on MAC or *run_setupper_LINUX* if on Linux.
Wait for the creation of the virtualenvironment and the launcher.

Double click on the launcher *OpenGUIbru2nii* that should have had appeared in the root folder of the code.

If something went wrong, please raise an issue explaining the problem [here](https://github.com/SebastianoF/bruker2nifti/issues).

## Alternative route: CLI

Add the root folder to your PYTHONPATH (how to do it is explained [here](https://stackoverflow.com/questions/11960602/how-to-add-something-to-pythonpath)).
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
