# Classification of Fermi-GBM Transients
This repository provides the official implementation for the automated classification of high-energy transients detected by the Fermi Gamma-ray Space Telescope. Using multivariate time-series data, our models distinguish between four primary classes: GRBs, TGFs, SFLAREs, and SGRs.

## Overview
The Fermi Gamma-ray Burst Monitor (GBM) triggers on thousands of transients annually. Accurate, rapid classification is vital for multi-messenger astronomy. This project utilizes deep learning (CNN-RNN architectures) to classify lightcurves with high precision, moving beyond traditional threshold-based algorithms.

Accuracy: 93% overall classification accuracy.

Classes: Gamma-Ray Bursts (GRB), Terrestrial Gamma-ray Flashes (TGF), Solar Flares (SFLARE), and Soft Gamma Repeaters (SGR).

Input: Multivariate time-series (NaI and BGO detector counts) from the Fermi-GBM public archive.      
