Welcome to the Spectrum-recovery wiki!

## Introduction: 
The discovery of exoplanets—planets orbiting stars other than our Sun—has transformed our cosmic perspective, challenging conventional notions about Earth's uniqueness and the potential for life elsewhere. As of today, we are aware of over 5,600 exoplanets. Detecting these worlds is the initial step; we must also comprehend and characterise their nature by studying their atmospheres. In 2029, [ESA Ariel Mission](https://arielmission.space/) will conduct the first comprehensive study of 1,000 extrasolar planets in our galactic neighbourhood.

Observing these atmospheres is one of the hardest data-analysis problems in contemporary astronomy. When an exoplanet transits its host star in our line of sight, a tiny fraction of starlight (50–200 photons per million) passes through the planet's atmospheric annulus and interacts with its chemistry, clouds, and winds. These faint signals typically range from 50ppm (for Super-Earth like planets) to 200ppm (for Jupiter like planets) in magnitude and are regularly corrupted by the noise of the instrument. A major component of this noise is due to the inevitable vibration of the spacecraft in space, known as ‘jitter noise’. This noise arises from the difficulties of maintaining precise pointing in low-gravity environments, as the spacecraft relies on spinning momentum wheels for stability. Akin to taking long-exposure images with a shaky hand, this noise poses a far greater challenge than the motion blur encountered in commercial photography applications. The photometric variation (∼200 ppm) caused by jitter noise alone is comparable to the variation exhibited by the planetary signal we aim to detect, undermining signals from small planets like Earths and super-Earths. Coupled with other sources of correlated and uncorrelated noises, it is proving difficult for us to achieve the strict technical requirement of the Ariel Payload design.

The task of this competition is to extract the atmospheric spectra from each observation, with an estimate of its level of uncertainty. In order to obtain such a spectrum, we require the participant to detrend a large number of sequential 2D images of the spectral focal plane taken over several hours of observing the exoplanet as it eclipses its host star. Performing this detrending process to extract atmospheric spectra and their associated errorbars from raw observational data is a crucial and common prerequisite step for any modern astronomical instrument before the data can undergo scientific analysis.

Evaluation: 

Evaluation is based on Gaussian log likelihood.

$GLL = -\tfrac{1}{2} \left( \log(2\pi) + \log(\sigma_{\text{user}}^{2}) + \tfrac{(y - \mu_{\text{user}})^{2}}{\sigma_{\text{user}}^{2}} \right)$

Here: 
* predicted spectra (μ_user)
* corresponding uncertainties (σ_user)
* ground truth pixel level spectrum (y)

The GLL values from each pair will be summed across all wavelengths and across the entire test set to produce a final GLL value (L). The final GLL value will be transformed into a score using the following conversion function:

$score = \tfrac{L - L_{\text{ref}}}{L_{\text{ideal}} - L_{\text{ref}}}$

We define L_ideal as the case where the submission perfectly matches the ground truth values, with an uncertainty of 10 parts per million (ppm) for AIRS and 1 PPM for FSG1. This ideal case is defined based on Ariel's Stability Requirement. For L_ref is defined using the mean and variance of the training dataset as its prediction for all instances.

The channels are weighted proportionally to the spectral channel width divided by the number of spectral points per instrument. Additionally, FGS1 weight has been doubled to emphasize its importance:

* FGS1: 2 × (0.2/1) = 0.4

* AIRS-Ch0: 1.95/282 ≈ 0.0069 per spectral point

The metric uses normalized versions of these weights, with fsg_weight set to 57.846 and all other channel weights set to 1.

The score will return a float in the interval [0, 1], with higher scores corresponding to better performing models. Any score below 0 will be treated as 0.





