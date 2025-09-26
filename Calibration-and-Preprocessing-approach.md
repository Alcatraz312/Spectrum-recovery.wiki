## Approach

<img width="1020" height="270" alt="image" src="https://github.com/user-attachments/assets/bb220495-bafe-4f0b-9b84-07315fbbe47d" />

### Preprocessing and calibration of the signal imagery:

#### 1. Analog-to-digital conversion:
Converting analog signals to digital by dividing the signal by gain and subtracting offset to get the raw signal.

#### 2. Masking hot and dead pixels: 
Dead pixels are the pixels in the imagery that do not respond to light, whereas hot pixels are very sensitive to light, so they always show high pixels. We have masked both of the pixels off the signal data. Hot pixels are masked using sigma clipping.

#### 3. Dark current subtraction:
Dark current is noise caused by the thermal generation of electrons inside the detector even when no light is falling on it. Therefore, it adds a bias to the signal. 

$\text{rawSignal} = \text{signal} - (\text{dark} \times \Delta t)$

where $\Delta t$ : Time integration --> Time exposure for that particular observation
Higher time exposure leads to a higher signal-to-noise ratio but also more dark current.

#### 4. Linearity correction:
Each pixel collects electrons when photons hit it. Ideally, the number of electrons collected should vary linearly with the number of photons, but as the pixel fills up, it starts responding less efficiently. It reaches near saturation; therefore, a damping factor is introduced. 
So to account for the damping factor causing the nonlinear dependence, we fit an n-degree polynomial.

$Q_{\text{measured}} = C_{0} + C_{1} Q_{\text{true}} + C_{2} Q_{\text{true}}^{2} + \cdots + C_{n} Q_{\text{true}}^{n}$

This causes bright parts of the spectrum to look less bright; this also biases everything downstream—especially transit depth calculations. 

#### 5. Flat field correction: 
Flat field is a map of the detector response to uniform illumination. Some pixels are slightly more sensitive than others for an identical incoming light. Flat field correction normalizes detector sensitivity so that every pixel responds equally to the same incoming flux.

$S_{\text{corr}} = \frac{S_{\text{raw}}}{F_{\text{sens}}}$

#### 6. Correlated double sampling (CDS): 
In infrared detectors, the detector is read twice per exposure:
* Start of the exposure: Contains detector reset noise and readout electronic noise
* End of the exposure: Contains the actual signal (photons + noise)

If we simply took the end frame, we'd keep a lot of noise.

CDS = End_frame - Start_frame

#### 7. Time Binning: 
Binning on the temporal axis is done to reduce the number of time points as it saves memory and smooths the light curves. Later we will try to increase the number of bins near ingress and egress edges to capture a better profile there. 

#### 8. Foreground Processing: 
Foreground is the background signal due to the other sources of light. We estimate the wavelength dependent foreground signal pixels, we take the average and subtract it from the point spread function or the main signal in the central part of the image. 
We just crop out the point spread function in the case of FGS sensor signals.




