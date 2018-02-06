### How the orientation is processed in the current version:

As specified in the ParaVision manual, all the relevant information to process a scan and obtaining the NifTi header should be in the visu_pars Bruker parameter file(*) (**).


0) Resolution, orientation and translation are parsed from visu_pars in separate arrays. They are combined together in a [standard](http://nipy.org/nibabel/coordinate_systems.html) 4x4 matrix M. 

1) The resulting matrix M is inverted, as switching from to ParaVision convention (scanner to image frame) to DICOM/Nifti (image to scanner frame).

2) The signs of the first two columns are imposed to be negative, and the third to be be positive - according to the fact that the provided transformation is DICOM-like (LPS) instead of NIFTI like (RAS)
(Left/Right, Anterior/Posterior, Inferior/Superior).

-------- Options ----------
- in the current version these options can not be accessed from the graphical user interface or the command line utility. 
To modify the [default value] they need to be changed in the source code.

3) frame_body_as_frame_head [False]: if True, the last 2 columns of the rotational part of M are switched. According to the fact we are dealing with quadrupeds and not with humans,
we need to switch the Anterior-Posterior with the Inferior-Superior direction.
Set frame_body_as_frame_head=True to set the biped orientation.

4) consider_subject_position [False]: optionally parsing the parameter SubjectPosition. It can be 'Head_Prone' or 'Head_Supine'.
Reason why this must be considered for a correct orientation and must be considered independently from frame_body_as_frame_head, is that this parameter can be
tuned to 'Head_Prone' even if the sample is supine to purposely switch from radiological to neurological coordinate systems.
E.G. If the subject is Prone and the scanner technician wants to have the coordinates in neurological he/she may consciously hack the variable vc_subject_position to 'Head_Supine'.

5) keep_same_det [True]: Finally, for safety, the same determinant of the input VisuCoreOrientation can be imposed on the final output M, switching the L/R direction if there is a mismatch.


-------


(*) This axiom does not appear to be true in ParaVision 5.1: there the parameter RECO_transposition in the reco parameter file seems to not be correctly translated into the VisuCoreTransposition parameter in visu_pars (see issue [#11](https://github.com/SebastianoF/bruker2nifti/issues/11), pointed out by Chris Rorden).
(**) This axiom does not appear to be true also in ParaVision 6. See issue [#33](https://github.com/SebastianoF/bruker2nifti/issues/33) and [#17](https://github.com/neurolabusc/Bru2Nii/issues/17) from Bru2nii. 