---
title: "Lab 05: Open- and Closed-Loop Temperature Control"
collection: teaching
permalink: /teaching/me-4005/lab-05-open-and-closed-loop-temperature-control/
---

[Back to ME 4005 made-easy notes](/teaching/me-4005/)

**Prepared by:** Md Riasat Morshed Khan

**Edited by:** Dr. Matt Nowinski

# Pre-Prelab

1.  I’ll start off with some clarification first- clarification regarding some terms.\
    Plant = It just means “system”- analogous (not similar though) to the concept of “system” from thermodynamics. Control engineers just like to call it that way.

2.  Tracing back to Lab 01. Remember, we like to think about everything in this lab in terms of input and output (or response if you may call it!). This lab exactly does that. When it talks about “Open Loop”, it means the following: (Full disclaimer! I will shamelessly copy-paste images from Dr. Southward’s presentation for this lab)\
    ![](/images/me4005/lab05/image1.png)

> Fig 1. Input-Output Paradigm for a “Open Loop” plant

3.  Now this warrants the question is there a closed loop then?\
    ![](/images/me4005/lab05/image2.png)

    Fig 2. Input-Output Paradigm for a “Closed Loop” plant

    Technically, the term “input-output” is not exactly accurate for a closed loop system/plant. However, let’s just go with that for the time being. Simply put, it is using its own output to be used as an input- ignore all other terms in Fig. 2. But you can see how the green arrow forms a closed loop?

4.  Remember Lab 03, where we talked about “time constant ($$\tau$$)”? It determines how fast/slow a system would reach a steady state? **Lower time-constant means faster arrival at the steady-state but more overshooting**. We’ll discuss “overshooting” later- don’t worry!

![](/images/me4005/lab05/image3.png)

Fig 3. Step Function

Now that you are a bit more familiar with the terms, we can go about discussing how would we know what our system looks like? Meaning, we need to characterize the system. Meaning, how fast it reaches a steady state, how much it overshoots, and so on.\
In the prelab, we talk about open loops only. Now, for an open loop, standard practice is we excite the system (or, plant) to some known signals and observe how it reacts. One such input signal is called step function. What does that look like though? Fig.3 depicts exactly what that looks like. You excite the plant to an excitation force and keep it that way for a particular time horizon.\
Now, interestingly enough, you are, in a way, applying “step-function” by your “enable heater” option, right? Meaning, you are constantly supplying heat to the source.\
Now, you may say, you also turn off the heater, but for a step function, the output never goes to 0, right? We’ll address this issue later.

> Well, the pre-prelab is already huge. Let’s directly get into the prelab!

# Prelab

## Temperature Control System Experiment

The content is pretty straightforward. Procedures are almost self-explanatory. Just a clarification on the term “steady state”. You might think steady-state to be a term used when the value concerned goes to 0. But no! A situation is called a steady state when the value goes to a constant value- not 0!

One more thing, the prelab document mentions that there will be noise in the data. **Question 1 for you- why is that? Can you vaguely remember anything from Lab 01?\
Question 2- why the response is called “open loop response”?**

## Temperature Control System Analysis

1.  From Lab 04 experience, can you tell what the second thermocouple is doing? What is it exactly measuring and how, as in, is it just hanging around in your table or connected to something?\
    Well, yet another **question**- the prelab document asks the students to calculate the statistical variance of the data. Can you tell why? Does it have anything to do with the noise?

![](/images/me4005/lab05/image4.png)

Fig 4. Response due to Different type of Excitation

What I would like to point out here is that equation 1 of the prelab is directly placed there from Dr. Southward’s slide. You can refer to the presentation I already mentioned for more information. But only if you have to- I am trying to capture the essence here. Let’s write down the equation once more in the interest of clarity,

$$
y(t) = y(\infty) + \left( y\left( t_{0} \right) - y(\infty) \right)e^{- (t - t_{0})/\tau}\ldots(1)
$$

**This is the response equation!** I am repeating again- this is the response equation. The question that instantly should come to your mind is, to what input? Well, this equation holds true as long as the system reaches a steady output. Say, you input a sinusoidal signal and the output will definitely not be a steady value, right? Hence, using this equation will be incorrect for sinusoidal input. Refer to Fig. 4 for more clarification on what I mean

2.  Now, I would like to go back to the first question I said I will get back to. Which was, am I really simulating a step input? Because if that was the case, I am not supposed to turn off the heater, right? Absolutely! So, for the “rise” part (as it’s called in the document) you are sort of observing the response due to the step function. But when it decays, it also follows an exponential decay. Mind you, our “rise” response is also exponential in nature, right? So, we sort of tricked to pack these two into one part! Smart, right! :P

### Code Explanation

1.  The only deliverable in the prelab is coding. You are given an equation, and you have two sets of data for heat flux, temperature from the built-in thermocouple in your sensor and temperature from the second thermocouple, right?\
    One set of data is for all the steady state thing- without turning up the heater, right? That is not the exciting part. We need to work on the other side where you enabled the heater (which is a step function like excitation)- that’s “rise” part. And when you disable the heater, the response is also exponential in nature. Which is “fall” part. So your second dataset comprises of two sets!

2.  If you are given $$y(\infty)$$, $$y\left( t_{0} \right),$$ and $$\tau$$, you can instantly plot the response in MATLAB, right? But here’s the deal. You don’t have either; you just have $$y(t)$$. So, you fit two plots, therefore obtain two exponential equations (because you are fitting the exponential data, right?) and you can come up with the unknown $$\tau$$ and $$y(\infty)$$, right?

Now comes the coding. If you are not familiar with MATLAB’s function handling, watch this short video from MATLAB themselves- [link to the video](https://www.youtube.com/watch?v=Ud7buvncHQ0&t=223s). And you will be using “fminsearch” function.

Now I will just copy-paste Dr. Southward’s slide completely.

![](/images/me4005/lab05/image5.png)

Fig 5. Simplification of Equation 1

This Fig. 5 is extremely important. Because that’s how you will code up the problem- at least the solution which is provided to you.

1.  You will start off with a set of $$y(\infty),\ y\left( t_{0} \right),\ and\ \tau$$ values which is $$p_{0}$$ in your code. For rise, and fall. Well, let’s just concentrate on the “rise”. “Fall’s will be similar to that.

2.  You will feed this through your function handle of $$y(t)$$. So it will have a functional value

3.  On the other hand, you have real data for rise, right? (for fall too. But let’s talk about the rise first). norm() function will check if the difference between the functional value at your given initial condition and your data matches. If not it decides upon new set of $$y(\infty),\ y\left( t_{0} \right),\ and\ \tau$$ values and keeps iterating until the error is almost zero. That’s what this line is doing **“pmin = fminsearch(@(p) norm(TRise - fittedexp(p, tRise)), p0);**

4.  After the iteration, MATLAB will spit out the set of $$y(\infty),\ y\left( t_{0} \right),\ and\ \tau$$ values, that is your p variable, which fits your data. By the way, mind you- MATLAB gave you the p. You need to substitute p values, that is, $$y(\infty),\ y\left( t_{0} \right),\ and\ \tau$$ into equation 1 to get the response.

Thus, you get the fitted curve for “rise”. Same for the “fall”.

Finally, I will end by pointing out one nifty MATLAB trick that’s been used in this solution code. The author used “h = figure()”, meaning assigning the figure object to a variable, right? (They might not use ‘h’ exactly, but you get the point!). Point is that way you can invoke specific figure by calling it anywhere in your code.

**Fun Analogy:** Think about this. If you know a guy and see somewhere in the lobby and wanted to say ‘Hi!’ but you forgot his name, then how would you call him, right? But if you know his name, then you just shout out “Hey Matt!” and he will respond. Similarly, if you name your figures, you can call them (well, “invoke” them) anywhere you want them in your code!

# Lab

## Before we start

There are some interesting points I would like to draw your attention to in regards to the relationship between Lab 4 and Lab 5.

In the Lab 4 we started off with a very basic equation where some heat is convected (just a fancy yet technical way of saying carried with) from outside. Which essentially means $$T_{\infty} > T$$. Anyway, we started off with $$hA\left( T_{\infty} - T \right)dt = mCdT$$ with this equation. This equation should look familiar to you while comparing with Dr. Southward’s slide- his version is basically $$\rho CV\frac{dT}{dt} = q_{h}(t) - q_{c}(t)$$. These equations are exactly the same similar. Note that, $$q_{c} = hA\left( T(t) - T_{\infty} \right)$$

$$
\begin{gathered}
\Rightarrow \frac{hA}{mC}\frac{dT}{dt} = q_{h}(t) - \left( T(t) - T_{\infty} \right) \\
\Rightarrow \tau\frac{dT}{dt} + T(t) = q_{h}(t) \\
\Rightarrow \ \tau\frac{dT}{dt} + T(t) = Ku(t)
\end{gathered}
$$

You understand that the whole $$T(t) - T_{\infty}$$ is represented as $$T(t)$$ and $$q_{h}$$ is basically your control input? If you can recall from Lab 4 Walkthrough, this $$\frac{hA}{mC}$$ term is called, time constant ($$\tau$$). Please check out the Lab Walkthrough discussion on time constant because that bit is extremely important for Lab 5 also! Just to refresh, time constant is one of the parameters as to how our system is performing (in fact, it is a performance parameter of a dynamic system/plant).

Here comes a super interesting part. The above equation is a first order ordinary differential equation. If you apply Laplace transform to an ODE and if you can identify your input and output, you can write your equation/plant/system in $$\frac{output}{input}$$ fashion. Which is, surprise…surprise…our age-old friend “Transfer Function”! So, this time, it looks like the following:

$$
\frac{T(s)}{u(s)} = \frac{K}{\tau s + 1}
$$

Now, what is this “s”, instead of time (t)- that’s a discussion for another day. But can you see how if you wish your output (here, $$T$$) to be, $$\tau$$ (which is basically bunch of constants) and what your input is, you can get values for K (which is your only unknown here). **This is the whole point of Lab 05!** To determine that K aka control parameters!

## Before We Start (2)

As I said this previously that $$\tau$$ sort of dictates how your system will behave in terms of how fast it reaches steady state, right? But since you’re applying control techniques, namely, K (we will talk more on what K is later in this tutorial), you are altering “natural” behavior, right?

1.  So, you will see different “settling time”.

2.  Peak overshoot- another thing to look for

3.  Steady-state error

**Brownie Point**: Point (c) is easy to understand, right? If your signal does not follow as your wish (which is a constant temperature value, in other words, which is called in this domain, a setpoint), that’s a bad thing, right?

Overshoot and settling time are basically trade-off. If you have more overshoot, then the system reaches to steady state earlier and vice versa.

## Before We Start (3)

What this PI controller means and what all these terms implicate is best explained in these 2 videos. Feel free to watch any of those:

1.  [PID Controller Explained](https://www.youtube.com/watch?v=fv6dLTEvl74&t=437s) by Real Pars channel

2.  [PID Control - A brief introduction](https://www.youtube.com/watch?v=UR0hOmjaHp0&t=300s) by “control guru” Brian Douglas

Feel free to go back to Dr. Southward’s lecture

## Manual Control Temperature

Question for you! Who/what is the controller here?

The steps are pretty straightforward for this part, right? Just watch if you are off of your setpoint and if you go higher, then turn off the heater and if you go lower, then turn up the heater. Simple! After acquiring data, you need to calculate the quantities I mentioned in Section 3.2. Look up the lab manual document. These are exactly what you are asked to calculate except for settling time. Steady-state error, peak absolute error (basically overshoot!)

## Automatic Control of Temperature

Let me copy-paste Fig. 2 again here

![](/images/me4005/lab05/image2.png)

Fig. 6: Input-Output Paradigm for a “Closed Loop” plant

To clarify, the red marked “Control” is your K, which are called gain. And this K is evaluated by two different methods- one is Proportional and another is Integrator- which combinedly form PI controller.

The point of this part is to see if you apply one method at a time instead of applying them combinedly, how your plant/system performs and what about when you apply them combinedly and draw a conclusion about your findings. And each time you set some values of K- both for proportional ($$KP$$) and integral controller $$(KI)$$.

So, you so far tried 3 cases, right?

1.  One for Proportional Control K ($$KP$$)only

2.  Another for Integral Control ($$KI$$) only

3.  Combinedly

Now, for the (c) point you try out different combination of $$K_{p}$$ and $$K_{i}$$ to see what gives you the best performance. You may ask what is the criteria for best option? Well, having big overshoot is not good, and minimizing the error (I am referring to the steady-state error) is the universal rule, right?

Important note here. Even though there is a mention for the range for KP and KI in the lab manual, the cheat sheet is as follows:

I FORGOT THE VALUES!

Kp = ~75?

Ki = 0.1?

Finally, comes the main experiment!

Now that you know what the best performing KP-KI pair is, now you will disturb system’s temperature and see, given your KP-KI pair, your system can come back to your desired setpoint (desired temperature).

I would conclude by saying that, this lab is mostly experiment-focused- not much ‘sophisticated’ data processing is required nor do you need super-complicated code to do that. Hence, a rare, easy lab in this course! Good luck!
