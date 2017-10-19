# Introduction

The provided project contains a simple painting application. The objective of the lab is to add three features: anti-aliasing to remove the jagged edge of the brush, a Gaussian blur brush, and an edge detection brush.

This lab will require you to edit Unity shader files. The shading language syntax is very similar to C and other languages based on it. Your edits will be to the part of the shader program called the fragment shader, which is invoked once for every pixel on the screen to determine that pixel's color. This setup allows us to easily compute the convolution of a function with an image by multiplying a matrix of precomputed values of the function (a kernel) with the pixels of the input image surrounding the output pixel as described [here](https://en.wikipedia.org/wiki/Kernel_%28image_processing%29).

*Note: you do not need to add any code outside of the marked TODO sections to complete the lab.*

# Anti-aliasing

![](https://github.com/ataiya/igd/blob/master/assets/anti-aliasing.png?raw=true)

- **Objective** understand how to implement a simple anti-aliasing
- In `ShadersCommon`, implement anti-aliasing by computing `subsamplePos`
- Experiment with different number of samples (`N`) and notice the effect on the visual quality

Anti-aliasing allows us to avoid aliasing like the above effect where edges appear jagged. This occurs because we are sampling a high-frequency signal (a hard edge) using a lower-frequency set of samples (the pixels) which makes it impossible to distinguish between a smooth curve and jagged curve (aliasing). We can mitigate this by using more than one sample for each pixel, and averaging their values (down-sampling). This method is known as Super-Sample Anti-aliasing. To sample the pixel into a rectangular grid, you can calculate the position of the sub-sample with the following expression:

    samplePos + pixelSize * float2(i,j) / (N - 1)

# Blur

![](https://github.com/ataiya/igd/blob/master/assets/blur.png?raw=true)

- **Objective** learn how to implement gaussian blur
- In `BlurShader`, compute `samplePos` to sample the pixels in a 5x5 neighborhood
- Compute `convolution` to be the sum of the products of the `kernel` and of the samples `tex2D(_MainTex, samplePos)`

A common operation in image processing, both as an effect by itself, and as a step in more complicated effects is the Gaussian blur operation. This operation is equivalent to a low-pass filter and works by convolving the image with a Gaussian function. The values of the Gaussian function that need to be multiplied with each pixel are hard-coded in the array `kernel`. The resulting expression to sum over each step is:

    convolution += kernel[kernelIndex] * tex2D(_MainTex, samplePos)

# Edge Detection

![](https://github.com/ataiya/igd/blob/master/assets/edge_detect.png?raw=true)

- **Objective** learn how to implement a edge detection filter
- In `EdgesShader`, implement the edge detection using the code from the gaussian blur and the provided kernels

By choosing a different function to convolve with the image, we can achieve different effects. One such effect is edge detection, which highlights areas of the image that contain changes in color or brightness. We will replace our Gaussian function with the following two kernels:

    1,  0,  -1,
    2,  0,  -2,
    1,  0,  -1

and

    1,  2,   1,
    0,  0,   0,
    -1, -2, -1

Which approximate the horizontal and vertical derivatives of the image. By applying these two convolutions in sequence we can achieve an effect that highlights the edges in the image. Your code for each of the two TODO sections should be exactly the same, only the kernel is different for the two passes.