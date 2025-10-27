---
content_type: page
description: This section covers Lectures 38 and 39.
learning_resource_types: []
ocw_type: CourseSection
title: Week 14
uid: 91f42844-de39-df8a-3812-24c45f7815b4
---

Lecture 38: The Discrete Fourier Transform (DFT) and FFT Algorithms
-------------------------------------------------------------------

### Summary

Introduced the {{% resource_link "51a12f1a-82bd-4b0e-8a8a-3a3f54cc206a" "discrete Fourier transform (DFT)" %}}. Talked about its history (Gauss!), properties (unitarity, convolution theorem), aliasing, special case of the type-1 {{% resource_link "7f6721d8-6103-43cf-893b-88412ad01842" "discrete cosine transform (DCT)" %}}, and applications (Chebyshev and other spectral methods for integration, PDEs, etcetera; signal processing, {{% resource_link "dc514639-8a14-4465-a0c9-d0c5f306823c" "Schönhage-Strassen algorithm" %}}), etc.

A {{% resource_link "ad494317-5a01-4f2d-97c7-6250c6988a3c" "fast Fourier transform (FFT)" %}} is an O(_N_ log _N_) algorithm to compute the discrete Fourier transform. There are many such algorithms, the most famous of which is the Cooley-Tukey algorithm (1965, though there were many precursors dating back to Gauss himself).

*   Lecture 38 handout: {{% resource_link edf5b798-bef2-f1cf-e687-a6bfcd32a03a "Fast Fourier Transform Algorithms (PDF)" %}}

Lecture 39: FFT Algorithms and FFTW
-----------------------------------

### Summary

Continued on fast Fourier transform (FFT). Talked about fast Fourier transform in the west (FFTW). The fast Fourier transform in the west is a software library for computing discrete Fourier transforms (DFTs) developed by Matteo Frigo and Steven G. Johnson at MIT. FFTW is known as the fastest free software implementation of the fast Fourier transform (FFT) (upheld by regular benchmarks). Like many other implementations, it can compute transforms of real and complex-valued arrays of arbitrary size and dimension in O(_N_ log _N_) time.

*   Lecture 39 handout: {{% resource_link f4e0fe09-545f-cf1a-9fa8-928385fcf412 "Fast Fourier Transform and Fast Fourier Transform in the West (PDF - 2.6MB)" %}}