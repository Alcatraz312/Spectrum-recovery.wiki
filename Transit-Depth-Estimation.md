## Detecting Ingress/Egress Edges:
Ingress is the start of the exoplanet passing in front of its host star, and the egress period is the end of this transit. 

We estimated the ingress/egress time bins using something called the 1-D Gaussian Derivative filters. The transitions are like edges in image processing; therefore, we apply edge detection filters. 
We perform convolution of the signal with the derivatives of the Gaussian kernel:

$G(x - x') = \frac{1}{\sqrt{2\pi}\,\sigma} \exp\left(-\frac{(x - x')^{2}}{2\sigma^{2}}\right)$  (1-D Gaussian Kernel)

#### About convolution:
Convolution of an image F with impulse response of L is just a linear translation invariant operator L working on image F. 

* For discrete vector space: 
$(F * L)(x) = \sum_{x'=-\infty}^{\infty} F(x')\,L(x - x')$

* For continuous vector space: 
$(F * L)(x) = \int_{-\infty}^{\infty} F(x')\,L(x - x') \, dx'$

Here L is just a kernel with which we are convolving the signal imagery F. Looking at the formula, we can simplify the definition of convolution, i.e., it is basically the all-space integration of the multiplication of the signal function with the kernel function (Gaussian kernel, in our case). 

For 1D signal its just the area under the curve after the multiplication --> Fourier transformation

An example image is shown below to visualize 1-D convolution of a gaussian function with a gaussian kernel:

![](https://mathworld.wolfram.com/images/gifs/convgaus.gif)

1. Convolving the light curve with the first derivative of the Gaussian kernel:
* Highlights the change in slope.
* The extrema (peaks of valleys) of this convolution correspond to transition centers. 

2. Convolving the signal with the second derivative of the Gaussian kernel:
* Emphasizes the curvature change.
* The extrema around the edges help refine the exact start and end of ingress/egress.



