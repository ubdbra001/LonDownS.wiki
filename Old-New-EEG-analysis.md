**On hold for now**

To-do:

1. Redraft Old-New Paper
  * Ascertain exact procedure used & correct accordingly
    * Who knows what happened...
2. Write script for importing detailed event list for EEG
  * Finish check_eventlists script
  * Work out how to convert times
3. Add events to files missing them
4. Write script to extract Old/New EEG data from recordings
  * Find beginning and end markers (?) & cut based on their times
5. Start writing pre-processing script:
  1. Check sample rate & down-sample if >500 Hz
  2. Bandpass filter: 0.3-30 Hz
  3. Change to average reference
  4. Epoch: SL (-100 to 900ms)
    * Take EGI amp delay into account (66ms?)
  5. Baseline correction (-100 to 0 ms)
  6. Artefact rejection
    * Remove trials based on looking
