---
title: "Python Cummins Equation Solver"
permalink: /code-and-software/cummins-equation-solver/
author_profile: true
---

[Back to Code and Software](/code-and-software/) · [Source code on GitHub](https://github.com/riasatmorshed/1DOF_CumminsEquationSolver)

A one-degree-of-freedom, time-domain solver for the Cummins equation, written in Python. Below is a read-only version of the educational notebook: a deliberately simple (and slow) implementation that walks through each term of the equation. The results section at the end shows the faster solver checked against WEC-Sim.

## The Notebook

$$
(M+A_\infty)\ddot{x} + \int_{0}^{\infty} B(\tau)\dot{x}(t-\tau)\,d\tau + Cx(t) = F_ext (t)
$$

where, M = Inertia/Mass\
$$A_{\infty}$$ = Added mass at infinity\
$$\int_{0}^{\infty} B(\tau)\dot{x}(t-\tau)\,d\tau$$ = Radiation Kernel\
$$C$$ = Hydrostatic Stiffness\
$$F_{ext} (t)$$ = Excitation Force in time domain\
$$x$$ = displacement/angular rotation\
$$H$$ = Wave Height\
$$\epsilon$$ = Phase of the incident wave\
$$\omega_p$$ = angular velocity of the incident wave\
$$F_{ext}^{p}$$ = magnitude of the incident wave

## Let's Focus on what are the given parameters.

We know from *hydrodynamic simulation based on boundary element method*,\
$$F(j\omega t)$$ = Complex valued wave excitation potential per unit amplitude\
$$B(\omega)$$ = Radiation Damping Coefficient in frequency domain\
$$A(\omega)$$ = Added Mass in frequency domain\
$$M$$ = Inertia/Mass from the geometry\
$$C$$ = Hydrostatic Stiffness from the mesh

## Let's tackle each component of cummins equation

### First Term: Inertia

**Inertia/mass of the body is known to us already**. However, we don't know the *added mass at infinity*. We technically can take the last value of the frequency domain, but it has the formula as follows (This is called Ogilvi's relation and I will add the derivation in the appendix):

$$
A_{\infty} = a(\omega_p) +\frac{1}{\omega_p} \int_{0}^{\infty} B(\tau) sin(\omega \tau)\,d\tau
$$

### Second Term: Radiation Damping Term:

#### Calculating $$B(\tau)$$ Only

This $$\int_{0}^{\infty} B(\tau)\dot{x}(t-\tau)\,d\tau$$- radiation kernel is unknown. But most importantly, we don't know the $$B(\tau)$$ term as well. We only know $$B(\omega)$$ from the BEM solver. The equation for this is:

$$
B(\tau) = \frac{2}{\pi} \int_{0}^{\infty} B(\omega) cos(\omega \tau)\, d\omega
$$

There are many ways to calculate the $$B(\tau)$$ term. But in my code, I have adopted the simplest one.

In that equation of $$B(\tau)$$, we first need to know what is $$B(\tau)$$? $$\tau$$ is technically a *time-lag* parameter. The way it works is it starts from $$0$$ to $$\Delta t$$, $$2\times\Delta t$$, $$3\times\Delta t$$, $$4\times\Delta t$$ and so on.

So, in a time-marching algorithm manner, it starts from your simulation time, you start fromm $$t = 0$$, substitute that into $$B(\tau)$$ equation, for $$t = 0$$, integrate over your frequency array, $$\omega$$. So for $$t = 0$$, you get one $$B(\tau=0)$$. Now, $$t = 1\times\Delta t$$,substitute that into $$B(\tau)$$ equation, for $$t =  1\times\Delta t$$, integrate over your frequency array, $$\omega$$. So for $$t =  1\times\Delta t$$, you get one $$B(\tau= 1\times\Delta t)$$ and so on. So, pythonically speaking, your $$B(\tau)$$ is an array of (1,`total time step`). Also, in a programming sense, $$\tau$$ is just how far ahead you have gone in your time-marching algorithm.

#### Calculating $$\int_{0}^{\infty} B(\tau)\dot{x}(t-\tau)\,d\tau$$

We have already pre-calculated $$B(\tau)$$, right? So, say, we have gone till $$5 s$$, so we will be slicing from the `B_tau` array till that $$5 s$$, and **convolve** with $$\dot{x}$$ backwards and multiply by $$\Delta t$$

### Third Term: Hydrostatic Stiffness

**Hydrostatic Stiffness of the body is known to us already**

### RHS Term: Excitation Force

This term looks innocuous but it's not! You can just interpolate the magnitude and phase of the complex-valued wave excitation potential and calculate as the following:

$$
F_{ext} (t) = \frac{H}{2} \times F_{ext}^{p} \times cos(\omega_p t - \epsilon)
$$

The reason I said this is not trivial is because, the sign inside the cosine would be plus or minus depend on the BEM solver you used. I used Capytaine, so I used **negative**

## The Code

``` python
#% Packages Import
import wecopttool as wot
import autograd.numpy as np
# import capytaine as cpy
# import xarray as xr
import matplotlib.pyplot as plt
```

``` python
H = 0.038 #wave height
Tp = 2.063; #
wp = 2*np.pi*1/Tp
fp = 1/Tp
```

``` python
#%% bem file read : Hydrodynamic Parameter
filepath = r"schmitt_bemOnly_wRotation.nc"
bem_file = wot.read_netcdf(filepath)
w = bem_file.omega.values #omega = rad/s
b_w = bem_file['radiation_damping'][:,4,4].values
a = bem_file['added_mass'][:,4,4].values
C = 10.76 #Nm/rad #hardcoded about center of rotation
a_w = np.interp(wp,w,a)
I = 0.1423 # about center of rotation
F_ext_compl = bem_file['excitation_force'][:,0,4].values
Fext_wp = np.interp(wp, w, F_ext_compl.real) + 1j*np.interp(wp, w, F_ext_compl.imag)
Fext_mag = np.abs(Fext_wp)
Fext_phase = np.angle(Fext_wp)
```

``` python
#%% Global Variable
tf = 100
delta_t = 0.0002
m = int(tf/delta_t)+1 #time-step counter
n = w.shape[0] #delta omega (frequency counter)
t = np.linspace(0,tf,m)
B_tau = np.zeros((m)) #Impulse Response Function
B_rad = np.zeros((m)) #Radiation Damping Force Term
F_ext = np.zeros((m))
x = np.zeros((m))
v = np.zeros((m))
Ft = np.zeros((m))
ramp_li=[]
```

``` python
def radIRF(w,b_w,tau,n):
    """
    w = omega array
    b_w = radiation damping array
    tau = time till the current time-step
    n = total number of delta w (freqeuncy.shape)
    """
    from scipy.integrate import quad
    sum = 0
    for j in range(1,n):
        del_wi = w[j]-w[j-1]
        del_bi = b_w[j]-b_w[j-1]
        m_i = del_bi/del_wi
        c_i = b_w[j-1]-m_i*w[j-1]
        b_i = m_i*w[j]+c_i
        func = lambda omega: b_i*np.cos(omega*tau)  
        temp,_ = quad(func,w[j-1],w[j])
        sum = sum + temp
    B_tau = sum * 2/np.pi
    return B_tau
```

``` python
def radDamp(B_tau, idx, xdot,delta_tau):
    """ B_tau = impulse response function
    delta_tau = delta t
    idx = current time-step
    xdot = velocity at current time-step
    """
    B_tau_time = delta_tau * np.sum(B_tau[:idx+1]*xdot[idx::-1])
    return B_tau_time
```

``` python
print("Calculating the Radiation Impulse Response Function")
for k in range(0,m):
    del_tau = t[k]
    if k%100==0:
        print(f'Calculating at time: {k: 0.2f}')
    B_tau[k] = radIRF(w,b_w,del_tau,n)
print("End of Radiation Impulse Response Function")
```

``` python
plt.figure()
plt.plot(t,B_tau)
plt.xlabel("Time (s)")
plt.ylabel(r"$\int_{0}^{\infty} B(\tau)\dot{x}(t-\tau)\,d\tau$")
plt.title("Radiation Impulse Response Function")
```

``` python
#%% Added Mass at infinity

def addedMass_inf (a_w,wp,B_tau,idx,t, dt):
    Ainf_array = a_w + 1/wp * dt * np.sum(B_tau[:idx+1]*np.sin(wp*t[:idx+1]))
    return Ainf_array

Ainf_list= np.zeros((m))
for p in range(0,m):
     Ainf_list[p] = addedMass_inf(a_w, wp, B_tau,p,t,delta_t) 
     
plt.figure()
plt.plot(t,Ainf_list)
plt.xlabel("Time (s)")
plt.ylabel(r"$A_infty (t)$")
plt.title("Infinity added Mass Calculation")
```

``` python
#%% Time-marching: Semi-implicit Euler

for i in range(0,m-1):
    
    #============Radiation Damping Part Calculation============#
    B_tau[i] = radIRF(w,b_w,t[i],n)
    B_rad[i] = radDamp(B_tau,i,v,delta_t)
      
    #============Excitation Force Part Calculation============#
    if t[i]<10*Tp:
        ramp = 1/2 * (1-(np.cos((np.pi)/(2*Tp)*t[i])))
        ramp_li.append(ramp)
    else:
        ramp = 1
        ramp_li.append(ramp)
    F_ext[i] = H/2 * Fext_mag* ramp * np.cos(wp*t[i]-Fext_phase)    #as per capytaine convention
    #============Total Force Part Calculation============#
    Ft[i] = F_ext[i]-B_rad[i]-C*x[i]
    #============Time Marching Algorithm: Explicit (Forward Euler)============#
    if abs(Ft[i]) > 1e6:
        print(i, t[i], Ft[i], B_rad[i], F_ext[i], x[i], v[i])
        break
    v[i+1] = Ft[i]/(I+Ainf_list[-1]) * delta_t + v[i]
    x[i+1] = v[i+1] * delta_t + x[i] #here, i am not using v[i], it is using v[i+1]- updated velocity- hence, semi-implicit
    if i%100==0:
        print(f"Time: {t[i]: 0.2f} s")
```

``` python
plt.figure()
plt.plot(t,np.rad2deg(x))
plt.xlabel("Time (s)")
plt.ylabel(r"Rotation Angle (degrees)")
plt.title("OSWEC Response")
```

## Results

<div class="img-grid">
  <figure>
    <img src="/images/code-and-software/cummins/ss_fit.png" alt="State-space fit of the radiation kernel against BEM data, magnitude and phase">
    <figcaption>State-space (vector-fitting) approximation of the radiation kernel against the BEM data, magnitude and phase.</figcaption>
  </figure>
  <figure>
    <img src="/images/code-and-software/cummins/ss_irf.png" alt="Radiation impulse response from B(omega) against the state-space model">
    <figcaption>Radiation impulse response function: computed directly from B(ω), and from the state-space model.</figcaption>
  </figure>
  <figure>
    <img src="/images/code-and-software/cummins/sphere_heave_comparison.png" alt="Sphere heave free decay, my solver against WEC-Sim, with the difference">
    <figcaption>Verification: free decay of a heaving sphere (z₀ = 1 m). The solver matches WEC-Sim to within 6 mm.</figcaption>
  </figure>
  <figure>
    <img src="/images/code-and-software/cummins/oswec_ss_comparison2.png" alt="OSWEC pitch in a regular wave, WEC-Sim against my solver">
    <figcaption>OSWEC pitch in a regular wave (H = 2.5 m, T = 8 s): WEC-Sim against my solver, using both convolution and state-space radiation.</figcaption>
  </figure>
</div>
