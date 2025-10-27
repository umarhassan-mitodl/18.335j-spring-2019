---
content_type: page
description: This section covers Lectures 35-37.
draft: false
learning_resource_types: []
ocw_type: CourseSection
title: Week 13
uid: f0c2e826-9307-e9b8-dfff-15f04276fcac
---
## Lecture 35: Chebyshev Approximation

### Summary

Explained connection of Clenshaw-Curtis quadrature and cosine series to Chebyshev polynomials. This leads into the general topic of Chebyshev approximation, and how we can approximate any smooth function on a finite interval by a polynomial with exponential accuracy (in the degree of the polynomial) as long as we interpolate via Chebyshev points.

Using Chebyshev approximation, explained how lots of problems can be solved by first approximating a nasty function via a polynomial, at which point one can just use easy methods for polynomials. Showed examples of root finding, minimization, integration, and solving ODEs via the {{% resource_link "efb440ef-f5e4-4d1c-b648-b55a71a7abf4" "ApproxFun" %}} package for Julia, which implements a modern version of these ideas (following in the tracks of the pioneering {{% resource_link "ef611bed-d968-478c-8c9f-a31885fbfd15" "Chebfun" %}} package for MATLAB).

### Further Reading

- {{% resource_link "8e1f6faa-6a15-433e-a8f3-47e88a898713" "Chebyshev polynomials" %}} on Wikipedia.
- Online book {{% resource_link "d9311e77-1d7b-47c4-a18f-b55423d3899e" "Chebyshev and Fourier Spectral Methods" %}} by John P. Boyd.

## Lecture 36: Integration with Weight Functions, and Gaussian Quadrature

### Summary

Discussed integration with weight functions: I = ∫w(x)f(x)dx ≈ I\\(_n\\) = ∑w\\(_i\\)f(x\\(_i\\)). Even if the "weight" w(x) is "nasty" (discontinuous, singular, highly oscillatory…), we can do some (possibly expensive) precomputations of w\\(_i\\) and x\\(_i\\) *once* and re-use them for integrating many "nice" (smooth) functions f(x) with only a few quadrature points.

One approach to this is weighted Clenshaw-Curtis quadrature: expand f(x) in Chebyshev polynomials, i.e. f(cosθ) in a cosine series, as before via a trapezoidal rule (DCT), and then compute the integrals ∫w(cosθ)cos(kθ)sin(θ)dθ in whatever way you can … possibly by a very slowly converging method, but you only need to compute these weight integrals *once* and can then re-use them for many different f(x).

An alternative approach (for real w ≥ 0, and w > 0 almost everywhere) is {{% resource_link "f7244ec9-8984-42c5-ab3a-e11c149af9f4" "Gaussian quadrature" %}}: fit f(x) to a polynomial of degree n–1 by evaluating at n points consisting of the roots of an orthogonal polynomial q\\(<em>{n+1}\\) of degree n, where the polynomials {q\\(_1\\),q\\(_2\\),…} are formed via Gram-Schmidt orthogonalization of the basis {1,x,x\\(^2\\),…} with the inner product (p,q)=∫w(x)p(x)q(x)dx. There is a beautiful proof that this integrates polynomials exactly up to degree 2n–1, it takes w(x) into account analytically, and by a more complicated analysis it converges exponentially for analytic f. Moreover, it turns out that finding {q\\(_1\\),q\\(_2\\),…} is equivalent to performing the Lanczos iteration with the real-symmetric linear operator x, leading to a three-term recurrence. We already saw one such three-term recurrence for the Chebyshev polynomials T\\(_n\\)(x), corresponding to the weight \\(\text{w(x)}=1/\sqrt{1-\text{x}^2}\\), and other weight functions give rise to other orthogonal polynomials with their own 3-term recurrences: w=1 gives {{% resource_link "f6f3cebf-559f-4779-bee8-690c22c0a9a4" "Legendre polynomials" %}}, but there are also {{% resource_link "84d6761c-01a9-4d12-ae4f-73ebdd6b41b5" "Gegenbauer polynomials" %}}, {{% resource_link "a05b82ab-76fd-4f63-a9b1-263b3eafba8e" "Laguerre polynomials" %}} for w=e\\(^{-x}\\) on 0…\\(\infty\\), {{% resource_link "4f9148b5-be39-48ad-9e1a-da3e2c87d80c" "Hermite polynomials" %}} for w=exp(-x\\(^2\\)) on -\\(\infty\\)…+\\(\infty\\), and others. Moreover, the Lanczos tridiagonal eigenvalues turn out to be precisely the roots of q\\(</em>{n+1}\\) that we want, while the eigenvectors turn out to give the weights, and for a long time this surprising(!) O(n\\(^2\\)) "Golub-Welsch" method was the method of choice for finding Gaussian quadrature nodes and weights.

### Further Reading

- {{% resource_link "95165d82-8c68-4e0a-9f47-9c23d6862a93" "A Comparison of Some Methods for the Evaluation of Highly Oscillatory Integrals" %}} (by G.A. Evans and J.R.Webster) describes the weighted Clenshaw-Curtis approach to oscillatory integrals.
- {{% resource_link "2ec7163f-57b5-4bef-9d98-776cecd93442" "Numerical Approximation of Highly Oscillatory Integrals (PDF)" %}} by Sheehan Olver.
- Read “Lecture 37” in the textbook *Numerical Linear Algebra*.
- O(n) methods have been discovered to find the Gaussian quadrature points and weights; see the references in the Julia {{% resource_link "7b23c75d-2f44-4387-b9a2-f9ecc1f6ccb7" "FastGaussQuadrature" %}} package.
- An influential recent comparison of Clenshaw-Curtis and Gaussian quadrature is: Trefethen, Lloyd N. {{% resource_link "8bdbb935-15cf-4466-8cb7-4cc92774012f" "Is Gauss Quadrature Better Than Clenshaw-Curtis?" %}}, *SIAM Review* 50 (1), 67-87 (2008).

## Lecture 37: Adaptive and Multidimensional Quadrature

### Summary

Discussed the importance of nested quadrature rules for *a posteriori* error estimation (Clenshaw-Curtis, Gauss-Kronrod, Gauss-Patterson) and adaptive quadrature. Discussed p-adaptive vs. h-adaptive adaptive schemes. Talked about multidimensional integration and the curse of dimensionality.