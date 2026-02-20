# Classification of Fermi-GBM Transients

Fermi Gamma-ray Space Telescope has detected a diverse range of gamma-ray transients17 since its launch in 2008. Over the years, Fermi has accumulated an extensive public18 archive of transient events. Traditional classification methods for these events typically19 rely on fixed thresholds, localisation accuracy, and characteristic light-curve features. However, in the current era of time-critical, multi-wavelength, and multi-messenger21
astronomy, rapid and reliable classification is essential to enable timely follow-up and coordinated observations. In this work, we develop and present two deep learning-based classifiers that integrate convolutional and recurrent neural network architectures. Using multivariate time-series inputs derived from Fermi-GBM data, our models are trained to distinguish among four classes of gamma-ray transients: Gamma-Ray Bursts (GRBs), Terrestrial Gamma-ray27
Flashes (TGFs), Solar Flares (SFLAREs), and Soft Gamma Repeaters (SGRs). Furthermore, the models are designed to flag events that do not conform to any of these categories, providing a pathway for identifying potentially new or rare transient types. Training was conducted using a carefully curated subset of high-confidence Fermi events. The resulting models achieve an overall classification accuracy of 93%, and identify approximately 2.5% of the triggers as outliers of unknown origin. When applied to Fermi events with uncertain classifications, our models assign 60% of them to the TGF category with over 60% confidence. These results demonstrate that incorporating deep learning-based classification into onboard or automated data pipelines can significantly enhance transient identification, minimize misclassification, and improve the discovery potential of new phenomena in future high-energy astrophysics missions

This repository provides the official implementation for the automated classification of high-energy transients detected by the Fermi Gamma-ray Space Telescope. Using multivariate time-series data, our models distinguish between four primary classes: GRBs, TGFs, SFLAREs, and SGRs.

## Overview
The Fermi Gamma-ray Burst Monitor (GBM) triggers on thousands of transients annually. Accurate, rapid classification is vital for multi-messenger astronomy. This project utilizes deep learning (CNN-RNN architectures) to classify lightcurves with high precision, moving beyond traditional threshold-based algorithms.

Accuracy: 93% overall classification accuracy.

Classes: Gamma-Ray Bursts (GRB), Terrestrial Gamma-ray Flashes (TGF), Solar Flares (SFLARE), and Soft Gamma Repeaters (SGR).

Input: Multivariate time-series (NaI and BGO detector counts) from the Fermi-GBM public archive.      
