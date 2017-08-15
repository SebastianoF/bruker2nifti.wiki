![https://github.com/SebastianoF/bruker2nifti/blob/master/screenshots/gui_annotated.jpg](https://github.com/SebastianoF/bruker2nifti/blob/master/screenshots/gui_annotated.jpg)

In clock-wise direction:

+ **Software version:** check this out as the Graphical User Interface (GUI) and the software functionality can have slight modifications from one version to another (for a list of enhancements and corrections from one version to another please check the [Releases](https://github.com/SebastianoF/bruker2nifti/wiki/Releases) wiki-page; to install the latest development version check [this](https://github.com/SebastianoF/bruker2nifti/wiki/Installing-latest-updates-and-in-development-mode) wiki-page).

+ **Web-page help:** this push-button will re-direct you to this page.

+ **Convert:** once the text-box `A` and `B` are filled with an input Bruker study and a folder where to store the converted study respectively, click here to convert the study. If the users requires a different name for the output study rather than the default one, the text-box `C` can be optionally filled with the new output name. No-spaces in input values in the text-boxes are allowed. 

+ **To convert additional parameters:** All the data to fill the header of a nifti image should be in the Bruker parameter file `visu_pars`. Nonetheless the user may want to convert in a readable and Python-editable format also some additional Bruker parameter files called `acqp`, `reco` and `method` (see ParaVision manuals for further informations). This can be done checking the flags get_acqp, get_method and get_reco.

+ **NifTi-1 NifTi-2 output selector:** There are two NifTi version: [NifTi-1](https://nifti.nimh.nih.gov/nifti-1) and [NifTi-2](https://nifti.nimh.nih.gov/nifti-1). The user can chose the output version changing the attribute of the attribute nifti_version.

+ **Correct the slope:** Check [this](https://github.com/SebastianoF/bruker2nifti/wiki/Notes-about-the-ParaVision-Format) for more information about the 'slope' of a Bruker scan.

## Real data example:
You can try the GUI on the publicly available dataset [bruker2nifti_qa](https://gitlab.com/naveau/bruker2nifti_qa/tree/master) (thanks to Mikaël Naveau).
+ Populate `A` with the path to a study to convert.
+ Populate `B` with an existing folder.
Please see the [Definitions](https://github.com/SebastianoF/bruker2nifti/wiki/Code-rationale,-definitions-and-structure#definitions-) of **scan**, **study** and **experiment**.





