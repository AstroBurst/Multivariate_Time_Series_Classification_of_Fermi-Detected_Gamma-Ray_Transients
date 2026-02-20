This repository provides the official implementation for the automated classification of high-energy transients detected by the Fermi Gamma-ray Space Telescope associated with the paper -

**Multivariate Time Series Classification of *Fermi*-Detected Gamma-Ray Transients Using Convolutional-Recurrent Neural Networks.**

Using multivariate time-series data, our models distinguish between four primary classes: GRBs, TGFs, SFLAREs, and SGRs.

**Paper Link:** https://arxiv.org/abs/2510.22412

# Classification of Fermi-GBM Transients

## Overview

Fermi Gamma-ray Space Telescope has detected a diverse range of gamma-ray transients since its launch in 2008. Over the years, Fermi has accumulated an extensive public archive of transient events. Traditional classification methods for these events typically rely on fixed thresholds, localisation accuracy, and characteristic light-curve features. However, in the current era of time-critical, multi-wavelength, and multi-messenger astronomy, rapid and reliable classification is essential to enable timely follow-up and coordinated observations. In this work, we develop and present two deep learning-based classifiers that integrate convolutional and recurrent neural network architectures. Using multivariate time-series inputs derived from Fermi-GBM data, our models are trained to distinguish among four classes of gamma-ray transients: Gamma-Ray Bursts (GRBs), Terrestrial Gamma-ray Flashes (TGFs), Solar Flares (SFLAREs), and Soft Gamma Repeaters (SGRs). Furthermore, the models are designed to flag events that do not conform to any of these categories, providing a pathway for identifying potentially new or rare transient types. Training was conducted using a carefully curated subset of high-confidence Fermi events. The resulting models achieve an overall classification accuracy of 93%, and identify approximately 2.5% of the triggers as outliers of unknown origin. When applied to Fermi events with uncertain classifications, our models assign 60% of them to the TGF category with over 60% confidence. These results demonstrate that incorporating deep learning-based classification into onboard or automated data pipelines can significantly enhance transient identification, minimize misclassification, and improve the discovery potential of new phenomena in future high-energy astrophysics missions


Accuracy: 93% overall classification accuracy.

Classes: Gamma-Ray Bursts (GRB), Terrestrial Gamma-ray Flashes (TGF), Solar Flares (SFLARE), and Soft Gamma Repeaters (SGR).

## Files
- all_events.csv - Contains the names of all the events from which we created our train and test datasets
- data_prep_DCL.ipynb - Data processing script.
- R_Conv_net -  Includes Model, architecture & analysis notebooks, and predictions.
- MI-DCL - Includes Model, architecture & analysis notebooks, and predictions.
- Calculating_det_angles - Helper functions
- Tools - Helper functions

## Data 
- Fermi GBM Trigger Catalog (FERMIGTRIG) - https://heasarc.gsfc.nasa.gov/w3browse/fermi/fermigtrig.html
  
<!-- Input: Multivariate time-series (NaI and BGO detector counts) from the Fermi-GBM public archive. -->
