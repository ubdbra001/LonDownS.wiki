# Resting state EEG analyses

* Extract data from original files	- Done

##Pre-processing steps:
1. Ensure sample rate is 500 Hz - Done
2. Add electrode montage file - Done
3. Exclude channels around the ears/temples/missing EOG - Done
4. Identify bad channels using [FASTER algorithm](http://www.sciencedirect.com/science/article/pii/S0165027010003894)?
  * This algorithm uses the correlation between channels, the variance of each channel, and the Hurst exponent to ID bad channels
  * 3 types of bad channels:
    * Missing channels
      * Will generally still be included in the recording
      * Should be flat but reference signal subtracted online so will _'contain'_ that
      * Think there may be a high correlation with one another (this is true of the EOG chans), so might be able to use this to ID other missing channels
    * Poor connections/Impedances
      * Generally will show big low frequency deviations in the signal
      * Relatively easily identified by one of the FASTER checks
      * Particularly so when higher frequency signal removed
    * Broken Channels
      * Not sure how to ID these if they don't fall into either of the latter categories
  * Filter beforehand? Seems to help
        * Temporarily filter?
        * Which pass-bands for filtering?
            * Looking for low frequency drift so maybe just <40 lowpass?
        * Is it able to detect broken channels
            * Are they flat?
            * Or is ref data subtracted?
        * Missing channels (e.g. EOG chans: 125-128)
            * Ref data subtracted from the missing channels
            * Easy to identify - Very high correlation with one another
5. Replace bad channels ID-ed in previous step
  * Spherical spline interpolation
    * Save dataset
    * Filter data?
        * Passbands?
        * Notch filter or cleanline?
            * If cleanline then should it be referenced first? to average?
        * Before interpolation?
    * Epoch?
        * Here or after artefact rejection?
        * Length of epoch? Does this relate to frequency bands used in analysis?
            * Generally yes, signals need to be decomposed into time/frequency signals and a min number of cycles/time is needed for different frequency bands
            * Time for at least 3-4 cycles needed for this decomposition, lowest frequency is Theta, so 1s epochs fine (just)
        * Range used in literature 1, 2, and 4 seconds…
        * Also need to consider striking balance to minimise data lost during artefact rejection
    * Artefact rejection?
        * Specific criteria?
            * Plus/Minus 100 uV?
        * Automatic/semi-automatic?
        * On continuous data or epoched data?
        * Can any kind or artefact correction be used?
            * ICA - Nope (Bell & Wolfe, 2008)
            * Independent channel rejection (ICR; He et al., 2007)
            * Artefact blocking (Mourand et al., 2007)
    * Needs some kind of spatial filter to account for volume conduction
        * Unless using a measure that is insensitive to volume conduction
        * Laplacian?
        * Beamforming? Is this applicable for DS groups (atypically shaped skull and structural brain differences)?
        * Where to do this? earlier?
    * Re-reference to average?
        * Does it need to happen?
        * Does this need to happen earlier?

* Resting state connectivity
    * Which particular approach?
        * Multivariate ve Bivariate?
            * Bivariate more common, but a bit limited
            * Multivariate would be better but could be difficult to interpret…
            * Mass-Bivariate best for now: testing connectivity between each pair of electrodes individually
        * Linear vs non-linear?
            * Probably linear…
            * Slightly easier to do and better established
            * Not mutually exclusive measures
        * Model-based vs data-driven?
            * Depends on what this means…
            * But if model-based needs hypothesis about what is happening or makes assumptions about structure, then probably data-driven approach more suitable...
        * Time or Frequency?
            * Probably frequency, but which frequency (see below)?
        * Directed or Non-directed
            * No a-priori hypothesis about direction, so probably best to look at non-directed initially
        * Do these relate to each other?
    * What are we going to look at?
        * Frequency band?
            * Delta (2-4 Hz)
            * Theta (4-8 Hz)
            * Alpha (8-12 Hz)
            * Beta (15-30 Hz)
            * Gamma? (30-80 Hz)
                * Link to Alzheimer’s in mice so may be a good idea...
        * Location?
            * Hippocampal/temporal areas?
        * Graph theory measures?

* Do we have specific hypotheses?
    * Typical development of cortical networks
    * Other Downs literature?
        * Less connected than controls - Imai et al. (2014)
            * NIRS
            * During sleep
            * Not sure about analysis…
    * Indication from Alzheimers? 
    * Aims of the project?







