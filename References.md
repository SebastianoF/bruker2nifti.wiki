
### Reference links:
+ [nifti format](https://nifti.nimh.nih.gov/nifti-1): official documentation.
+ [nifti format](https://brainder.org/2012/09/23/the-nifti-file-format/): unofficial documentation.
+ [nibabel](http://nipy.org/nibabel/): neuroimaging python library. 
+ [bruker format info](http://imaging.mrc-cbu.cam.ac.uk/imaging/FormatBruker): one of the few places where to find 
information about Bruker format, other than the official documentation stored under 
<PvInstDir>/prog/docu/english/pvman/D/Docs/D02_PvParams.pdf of the ParaVision installation. 

### Other available open source Bruker converter:
+ [pvconv](https://github.com/matthew-brett/pvconv): from Bruker to Analyze, Perl. Needs d3proc, therefore obsoleted in PV 6. See [issue 33](https://github.com/SebastianoF/bruker2nifti/issues/33).
+ [Bru2Nii](https://github.com/neurolabusc/Bru2Nii): from Bruker to Nifti, written in Pascal and provided with Graphical User Interface. Active and maintained alternative to the code proposed in this repository.
+ [mpi](https://github.com/francopestilli/mpi): from Bruker to Vistasoft or Analyze in Matlab. Conversion is based on the parameters contained in the **reco** parameter file. This
parameter file exists only if the image was created using ParaVision reconstruction.
+ [Bruker2nifti](https://github.com/CristinaChavarrias/Bruker2nifti): from Bruker to Nifti, Matlab (not maintained anymore?).
+ [Bruker2nifti.m](https://github.com/HGGM-LIM/fmrat/tree/master/code/Bruker2nifti.m) Matlab converter embedded in *fMrat*, an extension of [SPM](http://www.fil.ion.ucl.ac.uk/spm/) for pre-clinical fMRI rat time-series.
+ [mrtrix3/convert_bruker](https://github.com/MRtrix3/mrtrix3/blob/5b5ef203090fe8c615a7f35708422a50cc89eb00/bin/convert_bruker) a not easy to find Bruker to .mih format converter inside the [mrtrix3](https://github.com/MRtrix3) DWI analyses toolbox. Based as well on **reco** parameter file, not always available in Bruker file structures.
+ [dicomifier](https://github.com/lamyj/dicomifier) From bruker to DICOM and from DICOM to NifTI. Written in Python and C++.
+ [bruker](https://github.com/dvm-shlee/bruker) a most recent and maintained bruker data visualiser and converter, with the ambition of becoming a toolkit for further analysis of Bruker data. Written in python with an interesting GUI, it is recommended as alternative to the converter proposed here.