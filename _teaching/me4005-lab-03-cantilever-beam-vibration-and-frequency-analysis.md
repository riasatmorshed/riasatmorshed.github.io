---
title: "Lab 03: Cantilever Beam Vibration and Frequency Analysis"
collection: teaching
permalink: /teaching/me-4005/lab-03-cantilever-beam-vibration-and-frequency-analysis/
---

[Back to ME 4005 made-easy notes](/teaching/me-4005/)

**Prepared by:** Md Riasat Morshed Khan

**Edited by:** Dr. Matt Nowinski

# Pre-Prelab

Before we go any further, we might want to clarify some concepts regarding signal processing. Previously, we came across the concept of **Nyquist Frequency, Sampling Frequency** and so on.  We need to refresh those concepts because we have to do some serious DFT and spectral analysis in this lab!

Now, a question for you! At “High Speed DAQ” option at a sampling frequency of 2000 Hz and a buffer length of 15000 samples, how many seconds of data you are collecting? 

- Answer is 7.5 because at the sampling frequency of 2000 Hz, you are collecting 2000 “**points**” per second. And you are aiming to collect 15000 “points”. Hence, $$\frac{15000}{2000} \times \frac{\#}{\frac{\#}{seconds}\ } = 7.5$$ seconds.

Throwback to Lab 01: 

So, at the minimum, you cannot capture a signal whose frequency is above 1000Hz, right? Hint: Nyquist! If you attempt to do so, what will it result into? **Hint:** Alias…. 

**Further Clarification:** What do you mean by capturing a signal? Well, the MSP432- the DAQ is the one which is capturing the signal for you! There is “physical/very real” voltage signal is going on at a certain frequency and it’s your duty as an operator for a DAQ system to “catch” that signal at twice as high frequency as the “real/physical” voltage’s frequency (Nyquist!) 

# Prelab

## Part 04

Now, we are switching our gear straight to Lab 3 Part 4. First Question is why are analyzing characteristics in frequency space?

- Well, simply put, it is always “easier” to do analysis on frequency domain (Some may call it as Laplace domain and so on. (Note: A YouTube link to be added)

- Now some perspective what information does the frequency domain have to tell us? Since you are studying the beam vibration, you are basically looking for information, like, at what frequency does the beam vibrate, what is the natural frequency does the beam vibrate the most and so on and so forth. Now, say, you have a time-series data of your beam vibrating in real-time. Do a Fourier on it- get the frequency domain data (in other words, spectrum)- the peak in the spectrum will tell you at what frequency it was vibrating at. If you see multiple “peaks” meaning it is vibrating not only at one particular frequency but also in multiple frequencies which I will refer to later (when I will discuss one of the outputs of the Lab 03!)

To convert the time-domain “**Periodic_signal_7_harmonics.mat**” to frequency domain, you are basically asked to do Fourier Transform on it. Now, the nitty-gritty details of the code provided to the TAs are described in the following “Code Explanation” section. But before that, in the manual for the prelab, it says that the “Frequency range of interest is 0 to 100 Hz” and if you check the .mat file, you will find that fsamp = 4000Hz.\
**Question:** So, what do you make of this two information?

### Code Explanation: 

Even though the code is a straight up Fourier Transform code, there is a nuance to it in terms of why you have not used full signal that is given to you in the .mat file. Why you looped through only Ny number of points? Logically speaking, you need to consider the full N “points” of your signal?

\> This has to do with a basic concept of 1-sided/2-sided Fourier Transform. Without not getting into the details of what this is, just keep in mind that, if the sampling-Nyquist thing satisfies, you need only half of the sample points (in your case, Ny instead of N) to do the transform without losing any information! (Will add some intuition in the footnote!)

## Part 01

The first part is pretty straightforward. But there are several questions for you! 

**Question 01:** Why is it that our experimental setup works best with the first mode of vibration? Just to give you a perspective, refer to this link [Modes of vibration - Cantilever beam.](https://www.youtube.com/watch?v=bLGW7cWQGEY) 

**Question 02:** This is a two-fold question. First is do you find any similarities between the sensitivity of the strain gauge whose unit is (mm/volts) with the transfer function concept? \
Second one is why are you assuming a linear relationship as suggested in the Pre-lab manual.

## Part 02

**Question 01:** Before we start, just throwing a rather more of a linguistic question! Why is the stiffness being referred to as “Equivalent Stiffness”?  

**Question 02:** In addition to that, pre-lab manual asks, “If the beam stiffness has a non-linear behavior, think about why this might be the case”. How would you know from your data/plot that the beam stiffness has a non-linear behavior?  

## Part 03

For this part, to calculate the natural frequency, Refer to the following equations where $$\omega_{1n}$$ means the natural frequency for 1<sup>st</sup> mode of vibration (in rad/s obviously): 

$$
\begin{gathered}
\omega_{1n} = {1.875}^{2}\sqrt{\frac{EI}{\rho AL^{4}}}\ \\
\omega_{2n} = {4.694}^{2}\sqrt{\frac{EI}{\rho AL^{4}}} \\
\omega_{3n} = {7.855}^{2}\sqrt{\frac{EI}{\rho AL^{4}}}\ \
\end{gathered}
$$

And to plot the mode shapes refer to this equation: $$\cosh\left( \beta_{m}x \right) - \cos\left( \beta_{m}x \right) - \sigma_{m}(\sinh\left( \beta_{m}x \right) - sin(\beta_{m}s)$$

where,

| Mode | $$\beta_{m}L$$ | $$\sigma_{m}$$ |
|------|----------------|----------------|
| 1    | 1.87510407     | 0.7341         |
| 2    | 4.69409113     | 1.0185         |
| 3    | 7.85475744     | 0.9992         |

# Lab

## Part 01

We covered that in pre-Prelab.

## Part 02

**Question:** Why can the strain gauge only be used as a beam tip displacement sensor if the beam responds primarily in the first mode of vibration?
