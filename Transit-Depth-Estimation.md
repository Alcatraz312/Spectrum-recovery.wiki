## Detecting Ingress/Egress Edges:
Ingress is the start of the exoplanet passing in front of its host star, and the egress period is the end of this transit. 

We estimated the ingress/egress time bins using something called the 1-D Gaussian Derivative filters. The transitions are like edges in image processing; therefore, we apply edge detection filters. 
We perform convolution of the signal with the derivatives of the Gaussian kernel:

$G(x - x') = \frac{1}{\sqrt{2\pi}\,\sigma} \exp\left(-\frac{(x - x')^{2}}{2\sigma^{2}}\right)$  (1-D Gaussian Kernel)

#### About convolution:
Convolution of an image F with impulse response of L is just a linear translation invariant operator L working on image F. 

* For discrete vector space: 
$(F * L)(x) = \sum_{x'=-\infty}^{\infty} F(x')L(x - x')$

* For continuous vector space: 
$(F * L)(x) = \int_{-\infty}^{\infty} F(x')L(x - x') \ dx'$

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

We use a property of convolution, which says that the nth-order derivative of the convolution of a function F with kernel function K is the same as the convolution of F with the nth-order derivative of the kernel function K.

* First Derivative:
$\frac{\partial G(t - t')}{\partial t} = -\frac{t - t'}{\sigma^{2}} G(t - t')$

Convolving with the first derivative
$(F * G')(t) = \int_{-\infty}^{\infty} F(t')  \frac{\partial G(t - t')}{\partial t} \ dt'$

* Second Derivative: 
$\frac{\partial^{2} G(t - t')}{\partial t^{2}} = \left(\frac{(t - t')^{2} - \sigma^{2}}{\sigma^{4}}\right) G(t - t')$

Convolving with the second derivative
$(F * G'')(t) = \int_{-\infty}^{\infty} F(t') \frac{\partial^{2} G(t - t')}{\partial t^{2}} \ dt'$

Here, 
t --> time bin or index where we are evaluating the convolution result

t' --> Dummy variable/index

The following example plot shows the ingress/egress edge and center estimation using the convolution technique. 

![WhatsApp Image 2025-09-04 at 17 08 46_453e5eb8](https://github.com/user-attachments/assets/dac283b2-a446-4173-b93f-9fb06c7ae728)




