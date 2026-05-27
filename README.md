# Infant Resting-State EEG: Spectral Power and Aperiodic (1/f) Analysis

Welch PSDs, Morlet time-frequency analysis and FOOOF aperiodic fits on awake resting-state EEG from a healthy infant. The main question is whether posterior theta (4-7 Hz), the developmental precursor of adult alpha, is stronger than frontal theta. The infant vs. adult 1/f comparison also runs into a bandwidth confound, discussed below.

Coursework for CG 614 Human Brain Mapping, IIT Gandhinagar, 2026. [Report (PDF)](./report.pdf) | [Academia.edu](https://telaviv.academia.edu/SanjanaSingh)

## Data

One subject (sub-NORB00001) from OpenNeuro [ds004577](https://openneuro.org/datasets/ds004577), *Healthy infants resting-state EEG, UNAM Mexico* (Bosch-Bayard et al., 2022): 21-channel 10-20 EEG, 200 Hz, about 10.7 min of eyes-closed rest. The adult comparison uses PhysioNet [EEGBCI](https://physionet.org/content/eegmmidb/1.0.0/) (Subject 1, Run 2).

Research question: in awake resting infant EEG, is absolute theta power (4-7 Hz) higher over posterior than frontal scalp regions?

## Pipeline

1. Preprocessing: 19 channels kept (Pg1/Pg2 dropped), MNI305 electrode positions from the BIDS metadata, 1 Hz high-pass (Kaiser FIR), bad channels flagged by SD and inter-channel correlation, ICA (15 components, 2 removed) classified with ICLabel (`mne-icalabel`), spherical-spline interpolation.
2. Spectra: Welch PSD (2 s Hann, 50% overlap), Morlet TFR at O1, topomaps for delta/theta/alpha/beta.
3. ROI test: paired *t*-test on epoch-level mean theta power, 7 frontal vs. 7 posterior channels.
4. Extra credit: FOOOF/specparam aperiodic exponent for infant Cz vs. adult Cz (PhysioNet EEGBCI), with a note on why the bandwidths need to match.

## Results

- Posterior theta is higher than frontal: 22.35 vs. 13.35 µV²/Hz; *t*(218) = 15.47, *p* < .001, Cohen's *d* = 1.05 (95% CI [7.85, 10.14]).
- Theta and delta are strongest posteriorly and alpha is diffuse, which fits posterior theta being the infant precursor of alpha.
- Aperiodic exponent: infant β = 2.26, adult β = 1.55. The steeper infant slope is most likely an artifact of the hardware low-pass at 30 Hz, which inflates the fitted slope. With matched bandwidth you'd expect the opposite direction (Gao et al., 2017; Schaworonkow & Voytek, 2021).

Libraries: `mne`, `fooof`, `pingouin`, `scipy.stats`, `numpy`, `matplotlib`.

## Running it

```bash
git clone https://github.com/sanjanasinghx/infant-eeg-spectral-fooof.git
cd infant-eeg-spectral-fooof
pip install -r requirements.txt
# download sub-NORB00001 from OpenNeuro ds004577
jupyter notebook infant_eeg_spectral_fooof.ipynb
```

## Related repos

- [`eeg-erp-auditory-oddball`](https://github.com/sanjanasinghx/eeg-erp-auditory-oddball): adult EEG/ERP pipeline
- [`rsfmri-connectivity-cpm`](https://github.com/sanjanasinghx/rsfmri-connectivity-cpm): resting-state fMRI connectivity and CPM

## References

- Marshall, P. J., Bar-Haim, Y., & Fox, N. A. (2002). Development of the EEG from 5 months to 4 years of age. *Clinical Neurophysiology*, 113(8).
- Donoghue, T. et al. (2020). Parameterizing neural power spectra into periodic and aperiodic components. *Nature Neuroscience*, 23.
- Gao, R., Peterson, E. J., & Voytek, B. (2017). Inferring synaptic excitation/inhibition balance from field potentials. *NeuroImage*, 158.
- Schaworonkow, N., & Voytek, B. (2021). Longitudinal changes in aperiodic and periodic activity in the first seven months of life. *Developmental Cognitive Neuroscience*, 48.

## License

Code: MIT. Report text: CC BY 4.0.
