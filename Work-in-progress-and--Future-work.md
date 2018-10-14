* 80% coverage (from nosetest to coverall).
* Include the possibility of merging multiple studies in the same output folder, for when a subject is scanned one modality per session.
* Saving additional data and dictionaries with pickle instead of np.save.
* Refactor the second part of _getters.nifti_getter, as commented in lines 157-159.
* Add `sample_upside_down` flag in the GUI for when the parameter visuCoreSubjectPosition is not coherent with the sample position in the scanner.
* Add `offset_corrector` to correct for the offset (already correcting for slope)
