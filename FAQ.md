1. **What wavelength range can this classify over?**

   The templates used to classify your spectra are defined over the range 3,650 to 10,200 Angstroms. The process for classifying involves matching on specifically chosen spectral lines which range from 3,925 Angstroms to 10,000 Angstroms. Your spectrum should be defined for at least part of that range, although it need not span the full range and can be defined outside that range. Small wavelength coverage can lead to less accurate radial velocity, metallicity and spectral type estimates however. 

2. **Why is a template not showing during the eyecheck process?**

   The templates were compiled by averaging SDSS DR12 spectra for each spectral and metallicity type. In some cases, not enough spectra existed to provide a template. If you choose a spectral type in the eyecheck program for which a template is not available, nothing will be shown.

3. **I'm seeing an output of the form _setCanCycle: is deprecated.  Please use setCollectionBehavior instead_. What is this?**
   
   This is a warning output by the tkinter module for Mac users using the Anaconda distribution. It is a known warning as a result of their compiling tkinter into the distribution under an older version of OS X. It causes no issues or problems and can be ignored.

4. **Why can't I choose to classify my spectra as K8 or K9?**

   It is a general consensus (though by no means unanimous, ref. [Johnson & Morgan 1953][Johnson_Morgan], [Keenan & McNeil 1989](Keenan_McNeil)) that the K8 and K9 stellar types are sufficiently similar to their neighboring spectral types that they need not exist. Instead, the spectral classification jumps from K7 directly to M0. As such, we disallow selecting those spectral types in the eyecheck GUI. Corresondingly, the automatic spectral typing algorithm will not match to a K8 or K9 spectral type.
  
5. **Can I use my own templates?**
   
   Yes. You can choose to replace the templates in the [template directory](../blob/master/resources/templates), or else provide your own for the templates which don't exist. Note however, that templates must conform to specific conventions.

   a. In order to be recognized, the filename must take one of three forms: `SS.fits`, `SS_+M.M.fits`, `SS_+M.M_Dwarf.fits`. In these names, `SS` is the spectral type and subtype (e.g., M5) and `+M.M` is the [Fe/H] metallicity where you must specify the sign, either positive or negative (0.0 is considered positive) (e.g., +0.0, -0.5, +1.0).
   
   b. The template itself must be configured such that it is "normalized" to the flux at 8000 Angstroms. In other words, the flux in the template file must be divided by the flux at 8000 Angstroms, making the flux at that wavelength equal to one.

[Johnson_Morgan]: http://adsabs.harvard.edu/abs/1953ApJ...117..313J
[Keenan_McNeil]: http://adsabs.harvard.edu/abs/1989ApJS...71..245K