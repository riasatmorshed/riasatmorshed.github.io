---
title: "Lab 04: Transient Heat Transfer: Lumped Capacitance"
collection: teaching
permalink: /teaching/me-4005/lab-04-transient-heat-transfer-lumped-capacitance/
---

[Back to ME 4005 made-easy notes](/teaching/me-4005/)

**Prepared by:** Md Riasat Morshed Khan

**Edited by:** Dr. Matt Nowinski

# Pre-Prelab

We would like to start with a simple derivation for a “Lumped Capacitance System” starting from the first principle:

![](/images/me4005/lab04/image1.png) $$(Heat\ Transfer\ into\ the\ Body\ during\ dt) = (The\ increase\ in\ the\ energy\ of\ the\ body\ during\ dt)$$

$$
\begin{gathered}
\Rightarrow hA\left( T_{\infty} - T \right)dt = mCdT \\
\Rightarrow \frac{d(T - T_{\infty})}{T - T_{\infty}} = \  - \frac{hA}{mC}dt \\
\Rightarrow \ln\frac{T(t) - T_{\infty}}{T_{i} - T_{\infty}} = \frac{hA}{mC}t
\end{gathered}
$$

$$
\Rightarrow \ \frac{T(t) - T_{\infty}}{T_{i} - T_{\infty}} = e^{- \frac{hA}{mC}t} \tag{1}
$$

This derivation and the supporting photo are taken from Introduction to Thermodynamics and Heat Transfer by Yunus Cengel.

# Prelab

## Task 02

Before we proceed, keep in mind that we will carry out all our calculations keeping in mind that you are inputting 1000 W/m^2 heat into the system. This heat will manifest itself into temperature and that’s what you are plotting here. Let’s start!

- You may notice that there’s a term called $$\tau$$ which is called the “time constant”. If you are more observant, you will see that that $$\tau$$ is exactly the same of the inverse of $$\frac{hA}{mC}$$ . “Time constant” indicates how fast a system reaches its steady state. The less time constant is, the faster the system reaches its steady state. For your reference, in the equation above that we have $$T_{\infty}$$ which is basically $$T_{ss}$$ in your prelab document. And time-constant quantifies its fastness to reach that $$T_{ss}$$ or $$T_{\infty}$$- whatever you choose to call it. And $$T_{i}/T_{initial}$$ is equivalent to $$T_{air}$$.

- Another clarification regarding the “step function” is that step function activates to a certain value at a particular time and remain the same throughout rest of the time. MATLAB implementation of this is heaviside() function.

- For your reference, $$A_{h} = 0.0007497465\ m^{2},\ A_{s} = \ 0.0015757277\ m^{2},\ C_{aluminum} = 900\ Jkg^{- 1}K^{- 1}.$$

### Code-Explanation: 

- This one is a pretty straightforward code- without any terrible pitfall. Just use equation 1 and you are good to go with a time vector 0:10:2000 since you are asked to calculate the temperature at every 10 seconds with a maximum time of 2000 seconds.

- It is important to note that the way you calculate $$T_{\infty}/T_{ss}$$ is from the following equation and $$q_{measured}^{''}$$ is $$1000\ W/m^{2}$$.

$$
T_{ss} = T_{air} + \frac{q_{measured}^{''}}{h}(\frac{A_{h}}{A_{s}}) \tag{2}
$$

## Task 03

Before we proceed, keep in mind that we will carry out all our calculations keeping in mind that you are inputting 1000 W/m^2 heat into the system. This heat will manifest itself into temperature and that’s what you are plotting here. Let’s start! (x2)

**But there’s a twist. Normally that’s how you go about it, right? You introduce heat into the system, and then the effect is temperature. Here, you will be calculating Temperature. And then, calculate heat corresponding to those temperatures. A bit counterintuitive- I know!**

You will do the same calculation with the same parameter but this time with a numerical method. By numerical method, we mean that instead of using equation 1, you will be using equation 2,

$$
T_{i} = T_{i - 1} + \frac{1}{mC}(t_{i} - t_{i - 1}\lbrack{q_{i}^{''}}_{applied}A_{h} - hA_{s}(T_{i - 1} - T_{air})\rbrack) \tag{3}
$$

And then you will be using the following equation, that is equation 3 to calculate $${q^{''}}_{applied}$$ given that you have calculated $$T_{i}$$.

$$
q_{i}^{''} = \frac{mC}{A_{h}}\left( \frac{T_{i} - T_{i - 1}}{t_{i} - t_{i - 1}} \right) + h\frac{A_{s}}{A_{h}}(T_{i - 1} - T_{air}) \tag{4}
$$

### Code Explanation

- If you can recall from the earlier section that $$q''$$ works as a step function. From the notation, you can see that temperature is denoted as $$\mathbf{T}_{\mathbf{i}}$$, meaning, you are calculating$$\ T_{i}$$ for a time-vector, right? So basically, you need to create a $${q_{i}}_{applied}^{''}$$ vector whose length will be the same as the time vector and except for the first element (which will be 0) every other element will be $$1000\ W/m^{2}$$ (The notation is also, $$\mathbf{q}_{\mathbf{i}}$$, right?)\
  **NB:** The prelab document does not show it as i<sup>th</sup> element though but follow this notation mentioned here!)

- You will be calculating $$T_{i}$$ and $$q_{i}^{''}$$ in the same loop because you are using the value of $$T_{i}$$ in the same equation of $$q_{i}^{''}$$. Remember, this is your numerical calculation of $$q_{i}^{''}$$.

- When the question prompt is asking you to match $$q_{i}''$$- just what you calculated with the theoretical one, it basically asks you to see if your heat flux output looks like a step function. You can implement it any way you want, however, the solution code includes “**fplot()**” which is part of MATLAB’s symbolic toolbox, you don’t need to use fplot!

# Lab

## Experiments Using Configuration 1

Will add some images

The sole purpose of this section is to calculate h (heat transfer coefficient), Because your thermocouple is measuring $$T_{air}$$, heat flux sensor is measuring $$T$$ and $$q''$$. Therefore, from the following equation 5, you can calculate $$h$$:

$$
\begin{gathered}
q_{meas}^{''}A_{s} = q_{convection} = hA_{s}\left( T - T_{air} \right) \\
\Rightarrow h = \frac{q_{meas}^{''}}{T - T_{air}}
\end{gathered} \tag{5}
$$

Now, just a heads-up for $$T_{air}$$. As you can see, thermocouple will calculate this quantity, and hence the output would be a vector, right? To remind you again, Column 1 is time in seconds, Column 2 is heat flux in W/m2, Column 3 is sensor (and aluminum) temperature in °C and column 4 is air temperature in °C.

From this part, you are supposed to plot $$h\ vs.\ time$$ overlaying average $$h$$ (heat transfer coefficient) on it. **Plot Number 01!**

### Code Explanation

1.  This is a pretty straightforward part. Just use equation 5 and you are good to go. But again, to remind you, $$T_{air}$$ is a vector which varies with time. I mean, all the elements of the vector should be the same but since we don’t live in the ideal world, the measurement got in the way of this we get somewhat time-dependent $$h$$.

2.  Be familiar with MATLAB’s *yline()* function. It helps plot one single horizontal line at your preferred $$y = something$$ location

## Experiments Using Configuration 2

Will add some images

Recall, you have the following data with configuration 02- keep in mind, I am denoting the quantities as **“meas”** in the subscript, I mean, we are literally “measuring” it, right!

1.  $$T_{air}$$

2.  $$T_{meas}$$

3.  $$q_{meas}^{''}$$

Now, these are three graph students are supposed to plot:

1.  Time-dependent heat flux $$q''$$ (**which I’ll call** $$\mathbf{q}_{\mathbf{calc}}^{\mathbf{''}}$$) measured temperatures, $$T_{meas}$$ from configuration 2 using the following equation:

$$
q_{i}^{''} = \frac{mC}{A_{h}}\left( \frac{T_{i} - T_{i - 1}}{t_{i} - t_{i - 1}} \right) + h\frac{A_{s}}{A_{h}}(T_{i - 1} - T_{air})\ \ \tag{6}
$$

4.  Time-dependent temperature (**which I’ll call** $$\mathbf{T}_{\mathbf{calc}}$$**)** from measured heat flux (**which is** $$\mathbf{q}_{\mathbf{meas}}^{\mathbf{''}}$$) from configuration 2 by using the following equation:

$$
T_{i} = T_{i - 1} + \frac{1}{mC}\left( t_{i} - T_{i - 1} \right)\lbrack q_{meas}^{''}A_{h} - hA_{s}(T_{i - 1} - T_{air})\rbrack \tag{7}
$$

So, do you see what we are doing? First, we are calculating heat flux, $$q$$ from our measured temperature. And we will see something very weird (and interesting). This weird (and interesting) phenomenon can be traced back to the idea of numerical solution and discretization error of it. More on that later!

Second, we are calculating temperature, $$t$$ from our measured heat flux. Spoiler alert- we will see similar trend in this case but why? More on that later! (x2)

### Code Explanation

# Discussion

Will write after discussing some details with Dr. N- attaching my version of code just for reference which I am intending to refactor even more later.

# Appendix

'C:\Users\riasa\RiasatFolders\Academics\Spring 24\ME4005\Lab 4 - Heat Flux and Thermocouple'

``` matlab
clear; clc; close all;
Ah = 29*28/(1000^2); % area of heater, m2
As = 49*32/(1000^2); % area of aluminum block, m2
m = 14/1000; % mass of aluminum block, kg
C = 900; % specific heat of alu block, J/kg-K


%% Part 2 : Convection
data = readmatrix("config1t2.csv");
t = data(:, 1); % time (s)
q = data(:, 2); % heat flux (W/m2)
T = data(:, 3); % sensor T (C)
Tair = data(:, 4); % air T (C)

h = q ./ (T - Tair);

% plot it
figure
plot(t, h, "b.-")
xlabel("Time, t (s)")
ylabel("Heat Transfer Coefficient, h (W/(m2 K))")
title("Time-Dependent Heat Transfer Coefficient (Configuration 1)")

% get SS value
tSS = 80; % time where SS starts (s)
hSS = mean(h(t >= tSS));
fprintf("The steady-state average heat transfer coefficient (h) is %.2f W/(m^2 K).\n", hSS);

% add SS to plot
hold on
yline(hSS, "k--");
legend("Data", "Steady-State");

%% Part 3 : Conduction
data = readmatrix("config2t3.csv");
t = data(:, 1); % time (s)
q = data(:, 2); % heat flux (W/m2)
T = data(:, 3); % sensor T (C)
Tair = data(:, 4); % air T (C)
tStart = 3.5; % when did heater turn ON? (s)
q = q(t > tStart);
t = t(t > tStart);
T = T(t > tStart);
Tair = Tair(t > tStart);
figure
plot(t, T, "b.-")

xlabel("Time, t (s)")
ylabel("Temperature, T (C)")
title("Time-Dependent Temperature (Configuration 2)")

q_calc = zeros(1,length(t));

for i = 2:length(t)
    q_calc(i) = m*C/Ah .* ((T(i)-T(i-1))./(t(i)-t(i-1))) +(hSS .* As/Ah) .* (T(i-1)-Tair(i)); % this should be hSS?
end
q_calc(1) = q(1); %am I correct?
figure()
plot(t,q_calc)
hold on
plot(t,q)
legend('$q_{calc}$ from $T_{measured}$','$q_{measured}$', 'Interpreter', 'latex')
%% 
%Note: Now you can go about two ways to calculate temperature from Q''

T_calc = zeros(1,length(t));
for j = 2:length(t)
    T_calc(j) = T(j-1) + 1/(m*C)*(t(j)-t(j-1))*(q(j)*Ah-hSS*As*(T(j-1)-Tair(j-1)));
end
T_calc(1) = T(1);
plot(t,T_calc)
hold on
plot(t,T)
legend('$T_{calc}$ from $q_{measured}$', '$T_{measured}$', 'Interpreter', 'latex')
```
