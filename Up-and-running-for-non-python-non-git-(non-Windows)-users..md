
## Using the graphical user interface

Double click on *gui_run_setupper_MAC* if on MAC or *gui_run_setupper_LINUX* if on Linux.
Wait for the creation of the virtualenvironment and the launcher.
Double click on *runGUIbru2nii*.

## Alternative: running from command line


> "An expert is a person who has found out by his own painful experience all the mistakes that one can make in a very narrow field." -Niels Bohr

#### Create your local repository, create a python virtual environment, install the required libraries and run

+ Install git for your platform https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
+ Open a terminal (to know more about terminal https://www.learnenough.com/command-line-tutorial)
+ type `cd /path/to/folder` where /path/to/folder is the folder where you want to clone (create something more than a copy) the code.
+ type `git clone https://github.com/SebastianoF/bruker2nifti.git` to clone the repository.
Now you have a copy of the repository that is more than a copy! It contains all the past commits and it is referring to the current repository at the link https://github.com/SebastianoF/bruker2nifti.

The next step is to run the code with python: unix system have a "native" python already installed, that can be invoked typing `python`. The obvious choice is to add to the native version (can be under /System/Library/Frameworks/Python.framework) all the libraries required. Since the native python is used as well by the operative system, we suggest to avoid touching it; updating the version or installing incompatible libraries can cause unwanted problems (of the series 'ops, why my mouse is not working anymore?'). 

Creating a virtual environment where a different python lives independently from the native one, and use this interpreter to run your code is what we suggest:
+ Update the package manager pip with `pip install -U pip`. Under the remote hypothesis that pip is not installed yet, please install it following the instructions at the link https://pip.pypa.io/en/stable/installing/
+ Install Virtualenv with `pip install virtualenv`: this is the python library that enable you to create virtual environment for python http://python-guide-pt-br.readthedocs.io/en/latest/dev/virtualenvs/
+ In the project folder type `virtualenv virtualenv_for_bruker2nifti`. This command will create a virtual environment called virtualenv_for_bruker2nifti http://python-guide-pt-br.readthedocs.io/en/latest/dev/virtualenvs/
+ Activate the virtual environment with `source virtualenv_for_bruker2nifti/bin/activate`. 

If you get there, and everything worked, all of the commands related to python will access the python in the virtual environment called virtualenv_for_bruker2nifti. To deactivate the virtual environment and go back to the default prompt simply type `deactivate`. To reactivate, type again `source virtualenv_for_bruker2nifti/bin/activate`.
To play around type `python` to invoke python, type `2+2` and read `4`, finally type `quit()` to go back to the prompt with the virtual environment still active.

What is still missing are the libraries that the repository bruker2nifti requires. You will be glad to read that you do not need to download and install them individually. They are listed in the file 'bruker2nifti/requirements.txt', and you can install them all easily with one line command.
+ Type `pip install -r bruker2nifti/requirements.txt` (open the file bruker2nifti/requirements.txt if you are curious to see the libraries you are installing in your virtual environment).
+ test everything works typing `nosetests` in the prompt of the virtual environment. This will run a set of tests implemented inside the code and should provide a final OK.
+ finally type `python bruker2nifti/parsers/bruker2nii.py -h` to run the help of the parser that is exposing the main converter.
+ If your Bruker study is under /folder/input/bruker_study/subjet_name and you want to have it converted in the folder /folder/output/ please type:
```
python bruker2nifti/parsers/bruker2nii.py -i /folder/input/bruker_study/subjet_name -o /folder/output/
```
Now under /folder/output/ you should find the study converted.

Please send me an email for any problem (or raise an issue on github: https://help.github.com/articles/creating-an-issue/). 

#### Update the code to the latest version

After some days you downloaded the code, you may not have anymore the latest version respect to the one on the remote repository.
To always have the latest version of the code, type
```
git log 
```
and take a screenshot of the outcome.
Then type
```
git pull origin master
```
in the directory where you downloaded the code, to get the final version.
The latest version should always be better than the previous one. In case the latest version you pulled is not working correctly, or it is worst than the previous one, please send me the screen-shot via email, and explain me the problem.

#### Notes

A pessimistic note: many things may have gone badly so that you do not have a properly converted study, there can be versions clashing, bugs in the code, version of ParaVision and scanner settings that are not addressed in this version of the converter, things that I did not addressed in this wiki page and more. In trying to find a solution please note that you have a copy of an open source code and you can report bugs, open issues, blame me a lot, improve this wiki page, and try and find new solutions to your case that other users may benefit.
