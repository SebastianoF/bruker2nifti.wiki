
### Example: use bruker2nifti via Command Line Utility

Type
```
bruker2nii -h
```
to invoke the help of the Command Line Utility. To convert the study of the example proposed above, you can type:

```
bruker2nifti -i <data_folder>/raw/McGill_Orientation/a20130329_APM_DEV_Orient.j71 -o <destination_folder> -study_name my_study -nifti_version 1 -qform_code 1 -sform_code 2 -save_human_readable True -correct_slope True -verbose 1
```
Via the CLI the user can also convert only a single scan invoking `bruker2nifti`.
