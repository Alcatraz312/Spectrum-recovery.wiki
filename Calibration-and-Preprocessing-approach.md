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





