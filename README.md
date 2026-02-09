# Learning Probability Density Functions from Data

## Overview
This repository contains a Colab/Notebook solution for the assignment **Learning Probability Density Functions using data only**.  
The goal is simple: learn a data distribution from samples and compare learned density to the empirical distribution. The notebook trains generative models and estimates densities (KDE and model-based) to show where the model matches the data and where it fails.

Files:
- `predictive_probability_density_assignment_102316089.ipynb` — main notebook (Colab-ready).

## How to run
1. Open the notebook in Google Colab (or run locally with Jupyter).  
2. Upload the dataset when prompted (the assignment PDF describes the expected input).  
3. Run all cells. No special hardware required, but GPU speeds up model training.

## Results
A KDE estimate of the original data and a learned model density (from the trained generator) are computed and plotted for direct comparison.

## Observations
- The learned model approximates the central mass of the distribution reasonably well, but:
  - It underestimates tails and any sharp multimodal peaks. This is typical when using small generator networks and limited capacity in the discriminator.
  - Mode collapse is a real possibility: the generator may cover the highest-density region while missing low-probability regions entirely.
- KDE (nonparametric) provides a smoother, more faithful local shape if bandwidth is chosen carefully. Model-based approaches can generate unlimited samples but require careful architecture and training to match fine details.
- Training stability: adversarial training (if used) is noisy. Expect run-to-run variability; seed your runs if you want reproducible diagnostics.
- Practical takeaway: for exploratory analysis and visualization, KDE is usually better. For sample generation or downstream simulation, a trained generative model can be useful — but validate it on tail behavior and multimodality before trusting it.

## Limitations and next steps
- Current notebook uses a compact neural generator/discriminator which limits capacity. Increasing model size, training time, or using alternate losses (Wasserstein) will likely improve fit.
- Bandwidth selection for KDE was fixed; add cross-validation to choose bandwidth automatically.
- Reported constants come from one run. Repeat experiments with multiple seeds and report mean ± std for robust claims.
