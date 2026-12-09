---
title: "Lab 04 (Part 1): Solving ODEs Symbolically"
collection: teaching
permalink: /teaching/scientific-python/lab-04-part-1-symbolic-odes/
---

[Back to Scientific Python Class](/teaching/scientific-python/)

[Download this notebook (.ipynb)](/files/scientific-python/Lab04_Differential_Equations_Part01.ipynb){: .btn .btn--info}

``` python
import sympy as sp
from sympy import *
sp.init_printing()
```

**Solve the differential equation:** $$y ′ = 2 t ( 25 − y )$$ .

**Solution:** First identify the dependent and independent variable and define the dependent one as the **function** of the independet. This is a must for the way we are writing the code.

``` python
t=sp.symbols('t')
y=sp.Function('y')(t)
expr2= sp.Eq(sp.diff(y,t,1), 2*t*(25-y))
display(expr2)
solve2=dsolve(expr2)
display(solve2)
```

![](/images/scientific-python/lab-04-part-1-symbolic-odes/0db33cfe10daa209f50e182484317725ba9b9ecb.png)

![](/images/scientific-python/lab-04-part-1-symbolic-odes/11fc8d4a41288928cc5f592e0f25154746e8f9e9.png)

**Solve this differential Equations**

![CodeCogsEqn.png](/images/scientific-python/lab-04-part-1-symbolic-odes/a660deefa3c35743557aea1ed2eb86b7360edffb.png)

``` python
x=sp.symbols('x')
f= sp.Function('f')(x)
```

``` python
expr1= sp.Eq(x*sp.diff(f, x, 2)+sp.diff(f, x),x**3)
display(expr1)
solve1= sp.dsolve(expr1)
display(solve1)
```

![](/images/scientific-python/lab-04-part-1-symbolic-odes/a9270645192c74206ef631198bb1fae83e7bc120.png)

![](/images/scientific-python/lab-04-part-1-symbolic-odes/12f3f6342c4de10e370e6ef2f8024cf6e2d70138.png)

\#Differential Equations with Initial Conditions/Boundary Conditions

Solve this differential equation:

\begin{cases} y' = -{y^2\over x^2} \\ y(1)= {1\over 2}\end{cases}

``` python
x= sp.symbols('x')
y= sp.Function('y')(x)
expr2= sp.Eq(sp.diff(y,x,1),-y**2/x**2)
solve2=dsolve(expr2, ics= {y.subs(x,1): '1/2'})
display(solve2)
```

![](/images/scientific-python/lab-04-part-1-symbolic-odes/fe40a613ed01be420a52568d3fe92536e6586bb6.png)

Solve the initial value problem: $$d y/ d x = 2 x , y ( 0 ) = 2$$ .

``` python
y=sp.Function('y')(x)
expr3= sp.Eq(sp.diff(y),2*x)
solve3=sp.dsolve(expr3, ics={y.subs(x,0): '2'})
solve3
```

![](/images/scientific-python/lab-04-part-1-symbolic-odes/cf63454c7ed4c627d72ed8d3978adf2e2305687c.png)

![CodeCogsEqn.png](/images/scientific-python/lab-04-part-1-symbolic-odes/a660deefa3c35743557aea1ed2eb86b7360edffb.png) with the initial conditions

![CodeCogsEqn(1).png](/images/scientific-python/lab-04-part-1-symbolic-odes/1c466608633fc314047872dae7cf4fc867bdd214.png)

``` python
x= sp.symbols('x')
f= sp.Function('f')(x)
expr1= sp.Eq(x*sp.diff(f,x,2)+sp.diff(f,x),x**3)
display(expr1)

boundary={f.subs(x,1):0, sp.diff(f,x,1).subs(x,2): 1}
solve=sp.dsolve(expr1, ics=boundary)
solve
```

![](/images/scientific-python/lab-04-part-1-symbolic-odes/a9270645192c74206ef631198bb1fae83e7bc120.png)

![](/images/scientific-python/lab-04-part-1-symbolic-odes/bdcfa6d2b31df136de24a1f1afe27374eb440fdd.png)

``` python
```
