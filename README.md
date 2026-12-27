# REVE seizure prediction (research in progress)

A linear head on [REVE](https://huggingface.co/brain-bzh/reve-base), a frozen EEG foundation model, separating the 5 minutes before a seizure from recordings without seizures.

**Data:** one patient, CHB-MIT `chb01`. EEG is resampled to 200 Hz and cut into 10-second windows.

**Split:** train, validation and test are split by recording file, so windows from one file never appear in two sets.

**Status:** code written. No test results are published yet.

**Limit:** every "before a seizure" window comes from a file with a seizure, and every other window from a file without one. The model could be learning differences between recordings rather than a warning sign.

## Run

Requires access to the gated REVE model (`hf auth login`) and the chb01 `.edf` files plus `chb01-summary.txt` from PhysioNet.

```bash
pip install torch transformers numpy scikit-learn mne
python Preprocessing.py --data_dir path/to/chb01
python Train.py
```

`Train.py` keeps the head with the best validation balanced accuracy and saves it to `chb01_head.pt`. It does not yet score the test set.

This is research code, not a medical device.
