## Detecting Ingress/Egress Edges:
Ingress is the start of the exoplanet passing in front of its host star, and the egress period is the end of this transit. 

We estimated the ingress/egress time bins using something called the 1-D Gaussian Derivative filters. The transitions are like edges in image processing; therefore, we apply edge detection filters. 
We perform convolution of the signal with the derivatives of the Gaussian kernel:

$G(x - x') = \frac{1}{\sqrt{2\pi}\,\sigma} \exp\!\left(-\frac{(x - x')^{2}}{2\sigma^{2}}\right)$  (1-D Gaussian Kernel)
