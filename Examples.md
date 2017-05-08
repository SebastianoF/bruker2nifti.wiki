### From command line

Type
```
python parsers/bruker2nii -h
```
for help and see the options.

You can convert a study from the parsers without any installation, with 
```
python parsers/bruker2nii -i path/to/bruker/study -o path/to/output/folder
```
To convert a scan, to modify the code or to call the code with an import within other python module it is recommended to
install the python package as a library following the next instructions.

### In a python module

You can add the bruker2nifti folder in your PYTHONPATH, or you can install 
the converter as a library (next section more instructions on this).

To convert a Study:
```
from bruker2nifti.study_converter import convert_a_study

path_folder_study = '/Volumes/Examples/study_name'
path_folder_output = '/Volumes/Examples/folder'

convert_a_study(path_folder_study,
                path_folder_output)

```

To convert a Scan:
```
from bruker2nifti.scan_converter import convert_a_scan


path_folder_scan = '/Volumes/Examples/study_name/3'
path_folder_output = '/Volumes/Examples/folder'

# conversion
convert_a_scan(path_folder_scan, 
               path_folder_output)

```


