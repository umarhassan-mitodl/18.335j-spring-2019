---
content_type: page
description: This section covers Lectures 1-2.
draft: false
learning_resource_types: []
ocw_type: CourseSection
title: Week 1
uid: 6950d4a0-73bc-0d04-aa63-962ae31c42a2
---
## Lecture 1: Course Overview, Newton's Method for Root-Finding

### Summary

Brief overview of the huge field of numerical methods and outline of the small portion that this course will cover. Key new concerns in numerical analysis, which don't appear in more abstract mathematics, are (i) performance (traditionally, arithmetic counts, but now memory access often dominates) and (ii) accuracy (both floating-point roundoff errors and also convergence of intrinsic approximations in the algorithms).

As a starting example, we considered the convergence of Newton's method (as applied to square roots); see the handout and Julia notebook below.

- Lecture 1 handout: {{% resource_link "0a734ecc-94b6-0a26-2134-88e68588bc8d" "Square Roots via Newton's Method (PDF)" %}}
- Lecture 1 notebook: {{% resource_link "e0ddda0c-9a37-4689-b788-aab5472393f2" "Square Roots" %}}

### Assignment

- {{% resource_link "6e673088-5b20-bd04-6cbd-e805d15a4835" "Problem set 1 (PDF)" %}}
- Problem set 1 notebook: {{% resource_link "f6a6a10a-6943-4dc3-b917-7d5c8be9b799" "Problem set 1" %}}
- {{% resource_link "e03746c6-51f0-a76f-651d-918a0aa0dd10" "Problem set 1 solutions (PDF)" %}}
- Problem set 1 solutions notebook: {{% resource_link "33ba2348-454b-4209-a150-5691e4ae9b22" "Problem set 1 solutions" %}}

### Further Reading

- [Newton's method](https://en.wikipedia.org/wiki/Newton's_method) from Wikipedia is a reasonable starting point. Googling "Newton's method" can find lots of references.
- Beware that the terminology for the {{% resource_link "a7471a7b-d40d-49ec-9312-4fe6a1f6792d" "rate of convergence" %}} (linear, quadratic, etc.) is somewhat different in this context from the terminology for discretization schemes (first-order, second-order, etc.); see e.g. the linked Wikipedia article.

## Lecture 2: Floating-Point Arithmetic

### Summary

The basic issue is that, for computer arithmetic to be fast, it has to be done in hardware, operating on numbers stored in a fixed, finite number of digits (bits). As a consequence, only a *finite subset* of the real numbers can be represented, and the question becomes *which subset* to store, how arithmetic on this subset is defined, and how to analyze the errors compared to theoretical exact arithmetic on real numbers.

In floating-point arithmetic, we store both an integer coefficient and an exponent in some base: essentially, scientific notation. This allows large dynamic range and fixed *relative* accuracy: if fl(*x*) is the closest floating-point number to any real *x*, then |fl(*x*)-*x*| \< ε|*x*| where ε is the *machine precision*. This makes error analysis much easier and makes algorithms mostly insensitive to overall scaling or units, but has the disadvantage that it requires specialized floating-point hardware to be fast. Nowadays, all general-purpose computers, and even many little computers like your cell phones, have floating-point units.

Went through some simple examples in Julia (see notebook below), illustrating basic syntax and a few interesting tidbits, in particular on the accuracy of summation algorithms, that we will investigate in more detail later.

Overview of floating-point representations, focusing on the IEEE 754 standard (see also handout from previous lecture). The key point is that the nearest floating-point number to *x*, denoted fl(*x*), has the property of *uniform relative precision* (for |*x*| and 1/|*x*| less than some *range*, ≈10308 for double precision) that |fl(*x*)−*x*| ≤ εmachine|*x*|, where εmachine is the relative "machine precision" (about 10−16 for double precision). There are also a few special values: ±Inf (e.g. for {{% resource_link "3f2d68c0-942d-40f5-9b5e-496887259177" "overflow" %}}), {{% resource_link "064d89b5-2109-46c5-a2b5-285e8942a5fc" "NaN" %}}, and ±0 (e.g. for {{% resource_link "1414a274-b06a-4e79-a914-861d9a13baae" "underflow" %}}).

- Lecture 2 handout:
- {{% resource_link "8a6bbaef-86f4-496b-91a0-0ae5d3444e0a" "Floating-Point Arithmetic" %}}
- {{% resource_link "88129903-3165-275f-3b15-ae8b172e6de8" "Some Myths about Floating-Point Arithmetic (PDF)" %}}

### Further Reading

- {{% resource_link "252edce0-dd45-4be6-a44e-574254d401bb" "What Every Computer Scientist Should Know About Floating Point Arithmetic" %}} by David Goldberg.
- {{% resource_link "84d1b56e-5d0d-4e63-9041-061834dfce23" "How Java’s Floating-Point Hurts Everyone Everywhere (PDF)" %}} by William Kahan and Joseph Darcy. This article contains a nice discussion of floating-point myths and misconceptions.
- Read “Lecture 13” in the textbook *Numerical Linear Algebra*.

## Julia Tutorial

We introduced {{% resource_link "638fdd0c-2b21-4b94-9909-19cac8f05d05" "the Julia Programming Language" %}} that we will use this term.

- {{% resource_link "fb66800c-466e-fd52-4aa5-d76ddf928bf5" "Julia & IJulia Cheat-Sheet (PDF)" %}}
- {{% resource_link "ff680e9d-d985-7804-f64e-6f3bf523f80e" "Introduction to Julia (PDF)" %}}
- {{% resource_link "c6c6b336-35d1-4891-abe8-8049622e1732" "Julia for Numerical Computation in MIT Courses" %}}