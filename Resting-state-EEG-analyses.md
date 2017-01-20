# Resting state EEG analyses

###Goals:
* Comparison between DS and TD children
* Relating RS measures to other outcome measures (e.g. mental age measures)
* Cross sectional trajectory analysis (Depends on stability of measure)
* Relating these measures to project specific measures

###Questions:
* Graph theoretical measures appropriate for looking at these? Are there better measures?
* Which approach best for approaching these questions using graph theory (e.g. Phase based, Power based, etc)?
* Robust to poorer data (e.g. Number of trials needed, etc)?


###Pre-processing steps:

1. **Extract data from original files - Done**

1. **Ensure sample rate is 500 Hz - Done**

2. **Add electrode montage file - Done**

3. **Exclude channels around the ears/temples/missing EOG - Done**
  * Channel numbers: ...

4. **Identify bad channels using [FASTER algorithm](http://www.sciencedirect.com/science/article/pii/S0165027010003894)?**  
  * This algorithm uses the correlation between channels, the variance of each channel, and the Hurst exponent to ID bad channels
  * 3 types of bad channels:
    1. Missing channels
      * Should be flat but reference signal subtracted online so will _'contain'_ that signal
      * Think there may be a high correlation with one another (this is true of the EOG chans), so might be able to use this to ID other missing channels
    2. Poor connections/Impedances
      * Generally will show big low frequency deviations in the signal
      * Relatively easily identified by one of the FASTER checks
      * Particularly so when higher frequency signal removed
    3. Broken Channels
      * Not sure how to ID these if they don't fall into either of the latter categories
  * Seems like filtering before running the algorithm helps with ID of bad channels
    * Most of the noise is line noise
    * Apply a notch filter or a ~40Hz low pass filter?
    * Depending on the specifics of the later analysis it may be worth doing this temporarily

5. **Replace bad channels ID-ed in previous step**
  * Spherical spline interpolation

6. **Filter data** - Needs to be done but not sure of specifics yet
  * Passbands?
    * High pass at 0.5 Hz
    * Lowpass depends on frequency bands being examined
  * If low pass is greater than 50 Hz then apply notch filter or [cleanline](https://www.nitrc.org/projects/cleanline/)?
    * If cleanline then should it be referenced first? to average?
  * Before interpolation? Does it matter?

7. **Epoch?**
  * Here or after artefact rejection?
  * Length of epoch? Does this relate to frequency bands used in analysis?
    * Range used in literature 1, 2, and 4 seconds…
    * Generally yes, signals need to be decomposed into time/frequency signals and a min number of cycles/time is needed for different frequency bands
    * Time for at least 3-4 cycles needed for this decomposition, lowest frequency is Theta, so 1 second epochs are fine (just)
    * Also need to consider striking balance to minimise data lost during artefact rejection
      * Longer epochs = more chance of a epoch being rejected

8. **Artefact rejection?**
  * What are the specific criteria?
    * Plus/Minus 100 uV?
  * Automatic/semi-automatic?
  * On continuous data or epoched data?
  * Can any kind of artefact correction be used?
    * ICA - No (Berg & Byrd, 2008; [Fujioka et al, 2011](http://www.sciencedirect.com/science/article/pii/S1388245710004840))
    * Independent channel rejection (ICR; [He et al., 2007](http://www.mitpressjournals.org/doi/abs/10.1162/jocn.2007.19.5.878))
    * Artefact blocking (Mourand et al., 2007; [Fujioka et al, 2011](http://www.sciencedirect.com/science/article/pii/S1388245710004840))

9. **Application of some kind of spatial filter to account for volume conduction**
  * Unless using a measure that is insensitive to volume conduction - Unlikely for initial analysis
  * Laplacian?
  * Beamforming? - Is this applicable for DS groups (atypically shaped skull and structural brain differences)?
  * Where to do this? earlier?

10. **Re-reference to average?**
  * Does it need to happen?
  * Does this need to happen earlier?



### Resting state processing options

To consider:

1. **Which particular approach?**
  * _Multivariate vs Bivariate?_
    * Bivariate more common, but a bit limited
    * Multivariate would be better but could be difficult to interpret…
    * Mass-Bivariate best for now: testing connectivity between each pair of electrodes individually
  * _Linear vs non-linear?_
    * Probably linear…
    * Slightly easier to do and better established
    * Not mutually exclusive measures
  * _Model-based vs data-driven?_
    * Depends on what this means…
    * But if model-based needs hypothesis about what is happening or makes assumptions about structure, then probably data-driven approach more suitable...
  * _Time or Frequency?_
    * Probably frequency, but which frequencies (see below)?
  * _Directed or Non-directed_
    * No a-priori hypothesis about direction, so probably best to look at non-directed initially
  * _Do these options relate to each other? If so, how?_
2. **What are we going to look at?**
  * Frequency band?
    * Delta (2-4 Hz) - Seems to be used a lot but not sure why...
    * Theta (4-8 Hz)
    * Alpha (8-12 Hz)
    * Beta (15-30 Hz)
    * Gamma? (30-80 Hz)
      * Link to Alzheimer’s in mice so may be a good idea...
    * Location?
      * Hippocampal/temporal areas?
      * Whole brain comparisons?
    * Graph theory measures?
      * Measure of small world network connectivity?
3. **Do we have specific hypotheses?**
    * Development of cortical networks
      * Development of longer range connections during childhood?
      * This development is delayed/impaired in DS?
    * Other Downs literature?
        * Less connected than controls - [Imai et al. (2014)](http://www.sciencedirect.com/science/article/pii/S1053811913004278)
            * Used NIRS
            * During sleep
            * Not sure about analysis…
    * Indication from Alzheimers literature? 
    * Aims of the project?
      * Risk/preventative factors involved in variability of Alzheimers onset in DS







