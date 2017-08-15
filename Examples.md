### Conversion Examples

A dataset of MR Bruker images where to test the code can be found [here](https://gitlab.com/naveau/bruker2nifti_qa/tree/master) (thanks to Mikaël Naveau).

In the following lines we will convert the images accessing bruker2nifti via  

+ Python command shell, 
+ Command Line Utility (CLI) to integrate it in a bash script,
+ Graphical User Interface (GUI).

All you need:  
+ The [dataset provided](https://gitlab.com/naveau/bruker2nifti_qa/tree/master) downloaded in a `<data_folder>`.
+ A python release with bruker2nifti installed.
+ A `<destination_folder>` where you want to store the converted data.


### Converting via Command Line Utility

Type
```
bruker2nii -h
```
to invoke the help of the Command Line Utility. To convert the study of the example proposed above, you can type:

```
bruker2nifti -i <data_folder>/raw/McGill_Orientation/a20130329_APM_DEV_Orient.j71 -o <destination_folder> -study_name my_study -nifti_version 1 -qform_code 1 -sform_code 2 -save_human_readable True -correct_slope True -verbose 1
```
Via the CLI the user can also convert only a single scan invoking `bruker2nifti`.

### Converting via Graphical User Interface

Check the next [wiki-page](https://github.com/SebastianoF/bruker2nifti/wiki/Graphical-User-Interface-Examples) to convert the data_set examples with the GUI.

