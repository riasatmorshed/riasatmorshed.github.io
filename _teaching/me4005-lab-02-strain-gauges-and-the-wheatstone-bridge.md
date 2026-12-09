---
title: "Lab 02: Strain Gauges and the Wheatstone Bridge"
collection: teaching
permalink: /teaching/me-4005/lab-02-strain-gauges-and-the-wheatstone-bridge/
---

[Back to ME 4005 made-easy notes](/teaching/me-4005/)

**Prelab**

1.  You can derive the expression for the output voltage in many different ways- you can do Kirchoff, or you can use voltage divider rule and so on. Bottomline is derive however you like.

    The rest of the prelab questions are pretty straightforward if you can recall basic circuit stuff. If not, then probably brush up on the electrical basics a bit.

2.  Even though this is trivial, it is brought up just to put things into perspective again. Our objective is to measure strain, and this is what the strain gauge does but we are dealing with the resistance, voltage and so on. Therefore, we need an equation to convert the resistance into the strain. The equation is as follows:

    $$
    \frac{\Delta R}{R} = GF \times \Delta\epsilon
    $$

    **Question:** How did we arrive at such kind of equation?

3.  Note: If you notice a bit attentively, you might discover that we again are interested in $$\frac{V_{out}}{V_{in}}$$ ratio. Remember what that is called?

> **Question:** Why are we using Wheatstone bridge to perform our strain gauge calculations? Won’t any simpler series/parallel circuit be sufficient?

**Lab**

1.  More often than not, students might forget to match the Matlab path with that of the mspgui.p path. This will save a lot of time troubleshooting ‘why the MSP432 interface is not showing up’ problem!

2.  One way Prelab is Lab is connected is students did the calculation for the “Test the Circuit” part in Prelab and doing it by hand in the lab. This will work as a sanity check.\
    So if a student seeks help, make sure the circuit is up and going in the first place.

3.  **Question:** Remember the neat rule for a Wheatstone bridge that, for the circuit in Figure 1, $$\frac{R_{1}}{R_{3}} = \frac{R_{2}}{R_{strain}}$$ and how is it related to offset voltage

4.  For a better lab report and reporting how experimental setup is affecting the result, go through the basic assumptions of “Simple Beam Theory”.\
    **Question:** Can you relate the assumptions with how the result might be affected by the experimental setup.

5.  **Question:** At 1000 Hz with a buffer length of 5000 samples**,** how many data points would you have in the graph obtained from the DAQ system for a single run?\
    **Another Question:** What would you prefer- High Speed DAQ or normal DAQ and why?

6.  For your ease of streamlining the calculation:\
    First, you calculate the strain, $$\epsilon = \frac{\frac{V_{out}}{V_{in}}}{GF} \times 4$$\
    Second, the stress is calculated using, $$\sigma = \frac{F \times L_{1} \times y}{I}$$

    Third, calculate modulus of elasticity, $$E = \frac{\sigma}{\epsilon}$$ for the first graph

7.  Think about the datasets overall. So, there are 5 loads, and you do each load 3 times. Therefore, 15 “data points” in total.

8.  For the second graph, there is a concept called “Confidence Interval”. If you are wondering about that, refer to this video [Confidence Intervals: Crash Course Statistics \#20](https://www.youtube.com/watch?v=yDEvXB6ApWc&t=249s)**. Refer to the appendix where I tried to explain what this means. Full disclosure- it seems like a tongue-twister!**

9.  For the third graph, you have to calculate the beam deflection. Now, there are two deflections. They are:

    $$
    \begin{gathered}
    \delta_{measured} = \frac{2L_{2}^{3}\epsilon}{3L_{1}h} \\
    \delta_{theoretical = \frac{FL_{2}^{3}}{3EI\ }}
    \end{gathered}
    $$

    Just a note. While you are using the E value for $$\delta_{theoretical}$$, you want to use the *theoretical* E value for the aluminum which happens to be 2710 kg/m^3.

Experiment:

![](/images/me4005/lab02/image1.jpg)

> $$
> R_{3}
> $$

The first thing that needs to be done is to build the circuit. This could be tricky considering the configuration of the Wheatstone bridge itself and identifying the resistors such as $$R_{1},\ R_{2}\$$and so on.\
To address this concern, one piece of advice should be building the circuit as it is in the circuit diagram. Refer to the Figure 1 below:

Figure 1. The building block for constructing the diamond-shaped Wheatstone bridge (a) The main figure we will refer to. (b) Arranging the WAGO connectors in a similar fashion to the original circuit. (c) Connect the resistors and identify them

And the $$R_{4}$$ is the resistors of the strain gauge. Now, both the wires coming out of the gauge will be connected to the WAGO connectors between $$R_{3}$$ and $$R_{2}$$.

1.  A very nifty hack is to consider each of the connectors as nodes/points in the circuit. For instance, some might get confused by the fact that each connector has multiple outlets, and they represent different points. Just remember this- one connector corresponds to each node. Refer to the labeled Figure 2 below:

    $$
    R_{11}
    $$

    $$
    R_{31}
    $$

![](/images/me4005/lab02/image2.jpeg)

> $$
> R_{21}
> $$

> Figure 2. Fully constructed circuit with the Output Wires being Labeled
>
> If you refer to Figure 1(a), you can see that between $$R_{1}$$-$$R_{2}$$, and $$R_{2}$$-$$R_{strain}$$ $$V_{out}$$ is measured and two black wires are coming out of that node.
>
> If things sound complicated, just remember that each connector is basically a node in the circuit!\
> **Do It Yourself:** A series connection of $$10\Omega$$ is worked out in Figure 3. Reason it out and do the parallel one by yourself.

![](/images/me4005/lab02/image3.jpeg)

Extra Connector

> Figure 3. A $$10\Omega$$ resistor is connected in series with the strain gauge resistor
>
> **Appendix**
>
> **Confidence Interval**
>
> Let’s say, you are taking a measurement of the height of the American people. Now, you can’t get the TRUE statistical quantity, like, mean, median, variance et cetera. Because that would require you to go ask EACH AND EVERY SINGLE American, right?
>
> So instead, what you do is you pick, say, 1000 people. Now the question is do these 1000 people represent ALL American? Does the statistical quantity, like, mean, median, variance et cetera TRULY represent all the American?
>
> To answer this question CONFIDENTLY (pun intended), let’s straighten up the term. The mean of the 1000 people- we call it “sample mean” from now on, alright? And we call the ACTUAL, TRUE mean as “population mean”. What is the value of population mean? Well, we don’t know what that number is, but we know that it exists somewhere!
>
> Now, if you select another 1000 people, the sample mean would be different, right? You select another 1000 people, that would be different again, right? So, each time you will get different sample mean. But the question remains among all the “sample mean”, which represents the TRUE mean?
>
> That’s why statisticians came up with this idea of confidence interval that what is the confidence level in your data to say that true population mean lies within the interval 95% of the times you sample.
>
> Hell lot of a tongue-twister, I know!
