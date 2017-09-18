# Introduction

In this lab you will use the provided skeleton project in lab07_ShaderPainting. The provided project contains a simple painting application. The objective of the lab is to add three features: anti-aliasing to remove the jagged edge of the brush, a Gaussian blur brush, and an edge detection brush.

This lab will require you to edit Unity shader files. The shading language syntax is very similar to C and other languages based on it. Your edits will be to the part of the shader program called the fragment shader, which is invoked once for every pixel on the screen to determine that pixel's color. This setup allows us to easily compute the convolution of a function with an image by multiplying a matrix of precomputed values of the function (a kernel) with the pixels of the input image surrounding the output pixel as described [here](https://en.wikipedia.org/wiki/Kernel_%28image_processing%29).

*Note: you do not need to add any code outside of the marked TODO sections to complete the lab.*

# Anti-aliasing

![](https://github.com/ataiya/igd/blob/master/assets/anti-aliasing.png?raw=true)

Anti-aliasing allows us to avoid aliasing like the above effect where edges appear jagged. This occurs because we are sampling a high-frequency signal (a hard edge) using a lower-frequency set of samples (the pixels) which makes it impossible to distinguish between a smooth curve and jagged curve (aliasing). We can mitigate this by using more than one sample for each pixel, and averaging their values (down-sampling). This method is known as Super-Sample Anti-aliasing.

In the file `ShadersCommon.cginc` there is a TODO section where you need to calculate the position of each sub-sample. The default implementation uses the same corner of the pixel for each sub-sample. You can calculate the position of the sub-sample with the following expression:

    samplePos + pixelSize * float2(i,j) / (N - 1)

This results in a rectangular grid of samples that cover the pixel. Try different values of N (where N > 1) to see how the number of samples affects the visual quality of the edge.

# Blur

![](https://github.com/ataiya/igd/blob/master/assets/blur.png?raw=true)

A common operation in image processing, both as an effect by itself, and as a step in more complicated effects is the Gaussian blur operation. This operation is equivalent to a low-pass filter and works by convolving the image with a Gaussian function. The sigma value of the function which determines the width of the curve controls how 'strong' the blur is.

The TODO for this section is in `BlurShader.shader` where you need to complete the code that computes the convolution of the Gaussian function with the image. The values of the Gaussian function that need to be multiplied with each pixel are stored in the array `kernel`. The resulting expression to sum over each step is:

    kernel[kernelIndex] * tex2D(_MainTex, samplePos)

# Edge Detection

![](https://github.com/ataiya/igd/blob/master/assets/edge_detect.png?raw=true)

By choosing a different function to convolve with the image, we can achieve different effects. One such effect is edge detection, which highlights areas of the image that contain changes in color or brightness. We will replace our Gaussian function with the following two kernels:

    1,  0,  -1,
    2,  0,  -2,
    1,  0,  -1

and

    1,  2,   1,
    0,  0,   0,
    -1, -2, -1

Which approximate the horizontal and vertical derivatives of the image. By applying these two convolutions in sequence we can achieve an effect that highlights the edges in the image.

Adapt the Gaussian blur convolution code to implement edge detection in the TODOs in `EdgesShader.shader`. Note the following:

 - Your code for each of the two TODO sections should be exactly the same, only the kernel is different for the two passes.

 - The edge detection kernel is 3x3 rather than 5x5, so adjust the loop bounds accordingly.

 - The sample position for each step is `input.uv + pixelSize * float2(i,j)`.

 - The kernel index for each step is `i + 3 * j`.
