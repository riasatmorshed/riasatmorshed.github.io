---
title: "Lab 01: Low-Pass Filters, Bode Plots and Sampling"
collection: teaching
permalink: /teaching/me-4005/lab-01-low-pass-filters-bode-plots-and-sampling/
---

[Back to ME 4005 made-easy notes](/teaching/me-4005/)

**Pre-Lab**

1.  What is a “Low-Pass Filter”? And in this context, which one is the LPF?

- ![](/images/me4005/lab01/image1.png)Simply put, “An electronic circuit that allows low-frequency signals to pass through while blocking high-frequency signals”. The circuit below is a low-pass filter, meaning that any signal which is higher than a cutoff frequency that goes through this circuit will be attenuated.\
  *Figure 1: Low Pass Filter (LPF)\*

- Now, how do we calculate the cutoff frequency for our case?\
  “The cutoff frequency is defined as the frequency at which the attenuation is equal to -3 dB” (NOTE: This is also equivalent to 50% of the power.)

- So, what is attenuation?\
  \
  Well, to answer that, we need to know a concept called “Transfer Function”. “The transfer function of a system, sub-system, or component is a mathematical function that models the system's output for each possible input”.\
  \
  In this context, we have a circuit, an R-C circuit, to be precise. We will input a signal, say, $$V_{in}$$ and across the load, there will be a voltage drop, meaning, there will be a $$V_{out}$$. Therefore, our transfer function will be $$\frac{V_{out}}{V_{in}}$$.\
  However, the formal definition is just that with a unit conversion to decibels represented as:

  $$
  TF = 20\log_{10}\left| \frac{V_{out}}{V_{in}} \right|
  $$

- How do we calculate the $$\frac{V_{out}}{V_{in}}$$?\
  Part of the pre-lab involves this where students have to derive a transfer function for the LPF (Low Pass Filter) circuit we are working on. The transfer function will turn out to be

  $$
  \begin{gathered}
  TF = \frac{1}{\sqrt{1 + j\omega RC}} \\
  \Rightarrow \ |TF| = \frac{1}{\sqrt{1 + (\omega RC)^{2}}}
  \end{gathered}
  $$

- Now, this transfer function has an amplitude and a phase because as we will see that this quantity is a complex number. So, we need to have information about its amplitude and phase and plot one after another for a clearer picture. This graph is called the Bode plot. And at the last part of the pre-lab students have to plot the bode plot. To know more about bode plot, you can follow this link: [Control System Lectures - Bode Plots, Introduction](https://www.youtube.com/watch?v=_eh1conN6YM&list=PLUMWjy5jgHK24TCFwngV5MeiruHxt1BQR).

- From the pre-lab, you know the cutoff frequency for your setup. By which we mean, For $$R = 3.3\ k\Omega\ and\ C = 0.33\ \mu F$$, and for TF = -3dB, we will get an $$\omega$$ which will be the cutoff frequency, which will be 146 Hz. And the corresponding phase will be the cutoff angle, which will turn out to be $$- 45{^\circ}$$.\
  **Note:** This will come in handy when you will be troubleshooting student’s PicoScope connections. More on that later.

> Up until now, we have discussed the “Pre-lab” stuff. Now we will move on to the Lab itself!

**Lab**

1.  How does PicoScope come into play?

- PicoScope can generate arbitrary signals of different shapes, such as, sine wave, square wave, gaussian and so on (Refer to the PicoScope User Guide). This way, we can generate signal by the arbitrary signal/waveform generator. For instance, while generating a sine signal, we can specify its amplitude and frequency.\
  In our context, the amplitude is the $$V_{in}$$. And across the circuit, if you measure the voltage that will be your $$V_{out}$$.\
  Importantly, the students will be tabulating the $$V_{out}$$ for the table below. Also, it is important to note how $$V_{in}$$ will also change due to the load. So, they are going to tabulate $$V_{in}$$ too.

|  | **V<sub>in</sub>(volts)** | **Frequency, f (Hz)** | **Frequency,** $$\mathbf{\omega}$$ **(rad/s)** | **V<sub>out</sub>** **(volts)** | **Attenuation (dB) (**$$\mathbf{20}\mathbf{\log}_{\mathbf{10}}\left( \left\vert  \frac{\mathbf{V}_{\mathbf{out}}}{\mathbf{V}_{\mathbf{in}}} \right\vert  \right)$$**)** | **Phase Angle,** $$\mathbf{\varphi}$$ **(degrees)** |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 1 |  | 20 |  |  |  |  |
| 2 |  |  |  |  |  |  |
| 3 |  |  |  |  |  |  |
| 4 |  |  |  |  |  |  |
| 5 |  |  |  |  |  |  |
| 6 |  | f<sub>c</sub> |  |  |  |  |
| 7 |  |  |  |  |  |  |
| 8 |  |  |  |  |  |  |
| 9 |  |  |  |  |  |  |
| 10 |  | 10,000 |  |  |  |  |

Table 1: LPF Frequency Response Data.

Thus fur, $$V_{out},\ V_{in}$$ and other relevant terms directly traces back to the prelab ideas. We input $$V_{in}$$ and gets $$V_{out}$$ and from that we can calculate the transfer function. By the way, you will be generating signals of more or less same magnitudes/amplitudes/volts/$$V_{in}$$. So, the parameter you will drastically change is frequency. You will go from 20Hz to 10,000 Hz as per the table.

If we put everything in place, plugging $$V_{in}$$, frequency ($$\omega$$) into the transfer function we can calculate the attenuation which is nothing but $$\vert TF\vert $$, and corresponding phase. And this is what Table 1 is about!

**Note:** The way Prelab and Lab are related is students plotted Bode plot in the prelab, remember? What was a bode plot again? Bode plot is a frequency response plot. You create an array of frequency that goes from, say, 0 to 10,000Hz and input this into the Transfer Function and you will get an array of amplitude and an array of angles. And that’s what comprises the Bode plot, right? Similarly, in this table, by keeping the $$V_{in}$$ same, you are trying out different frequencies and inserting into the same old transfer function and that should give you 10 different points, right?

If the students did their experiment right then these 10 discrete points should be same point in the bode plot if overlayed, right!

2.  Now comes the second and final aspect of the lab and how credible PicoScope is?

- Here, we will switch gear and talk about a concept called Nyquist sampling theorem. What is it? To quote, “the sample rate $$f_{s}$$ must be greater than twice the highest frequency component of interest in the measured signal”.

  To understand this, we need to realize that by PicoScope and all such machines, we are trying to capture the “real” signal. To accomplish this, PicoScope is “sampling” at a particular frequency, meaning, at a time interval $$\Delta$$, how many points the scope is trying to capture. That gives us a sampling frequency, $$f_{S}$$. The Nyquist theorem says that to capture the “real” signal fully, scope’s sampling frequency must be twice the signal of the real frequency.\
  \
  While the students are configuring the PicoScope, they set a particular sampling frequency using PicoScope’s spectrum settings (Refer to the PicoScope User Guide).\
  Say, a sampling frequency is set for 49 kHz. Therefore, your $$f_{Nyquist} = 24.5\ kHz$$. Which means you cannot capture signals- of whatever volts (because volt here is amplitude), that has a frequency higher than 24.5kHz. But how do we know for sure that we cannot capture it for its entirety? That’s when aliasing comes in. To get a feel for it, you can visit this link: [Spectrum - Nyquist frequency](https://www.youtube.com/watch?v=sgYkOkrlQ_E).

- Now, how would you know for sure that aliasing sneaked into your signal? Theoretically, you can tell by using Nyquist Sampling Theorem. But what does that manifest itself to the PicoScope.\
  That’s when we resort to the “Spectra”. For our context and to dumb the concept down a bit, if you have a signal of 30kHz which goes beyond your Nyquist limit, your spectra should have a peak at 30kHz. And other frequency would be somewhat of same sizes. But when aliasing kicks in, you will see peaks in your spectra in different frequency. Now what is spectra and what is frequency-domain and time-domain stuff, you may refer to this link: [Understanding Power Spectral Density and the Power Spectrum](https://www.youtube.com/watch?v=pfjiwxhqd1M). This video is pretty long- about 20 minutes. But this goes pretty deep into the idea of Power Spectral Density, Fourier Transform, Time-domain to Frequency-domain and what on. But these concepts, especially Fourier Transform will prove to be quite useful in later labs.

**Experiment**
