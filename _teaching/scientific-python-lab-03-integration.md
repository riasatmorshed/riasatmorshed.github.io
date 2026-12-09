---
title: "Lab 03: Symbolic and Numerical Integration"
collection: teaching
permalink: /teaching/scientific-python/lab-03-integration/
---

[Back to Scientific Python Class](/teaching/scientific-python/)

[Download this notebook (.ipynb)](/files/scientific-python/Lab03_Integration.ipynb){: .btn .btn--info}

``` python
#Importing the SymPy Library
import sympy as sp
from sympy import *
sp.init_printing()
#Importing the SciPy Library for Numerical Integration
import scipy as sc
from scipy.integrate import quad
import numpy as np
```

![120.1.PNG](/images/scientific-python/lab-03-integration/dd298901bf311dd96609f920b4b1ce7b311084c2.png)

``` python
#Basic
x,y=sp.symbols('x y')
expr1=sp.exp(-x)*x**2*sp.cos(x)
intrgrnd=sp.integrate(expr1, x)
display(intrgrnd)
#To simplify the expression we may use simplify() function
display(sp.simplify(intrgrnd))
```

![](/images/scientific-python/lab-03-integration/6b39084070de692f30485e68d930d92fd0d3133a.png)

![](/images/scientific-python/lab-03-integration/8085faefdc1439579ed1d923186eed43f230ded7.png)

![120.3.PNG](/images/scientific-python/lab-03-integration/80006022be797e333dc0b12f0f50ed9fea545c7b.png)

``` python
expr2 = sp.sin(x)**3*sp.exp(-5*x)
intrgrnd2=sp.integrate(expr2, x)
display(intrgrnd2)
display(sp.simplify(intrgrnd2))
```

![](/images/scientific-python/lab-03-integration/fce96f41de9bf7cf9e503a7778b46d20d59bd358.png)

![](/images/scientific-python/lab-03-integration/5a43d1f0ec9e2fadda1061e81ddf8ea84e997ef4.png)

![1202.PNG](/images/scientific-python/lab-03-integration/7eec6834cb3841321b3be51ac0b763c38f6872bd.png)

``` python
expr3 = (1+sp.sqrt(x))**sp.Rational(1,3)/ sp.sqrt(x)
intrgrnd3= sp.integrate(expr3, x).simplify()
display(intrgrnd3)
display(sp.simplify(intrgrnd3))
```

![](/images/scientific-python/lab-03-integration/4d8b31debbfd89590e638f98f555c5956cae3507.png)

![](/images/scientific-python/lab-03-integration/4d8b31debbfd89590e638f98f555c5956cae3507.png)

**(Definite) Integral with limits**

![120.PNG](/images/scientific-python/lab-03-integration/c4627c4fc0ecab8e3f1b0a3920e48dc10bb15ea6.png)

``` python
expr4 = sp.exp(x) / sp.sqrt(sp.exp(x) + 9)
intrgrnd3= sp.integrate(expr4, (x, 0, sp.log(4)))
display(intrgrnd3)
#the expression of the solution does not yield any numerical value- just a mathematical expression whose "value" is hard to understand. That is why we may want evalf() function to convert it to a numerical value
numeric=sp.integrate(expr4, (x, 0, sp.log(4))).evalf()
display(numeric)
```

![](/images/scientific-python/lab-03-integration/e48465831a569ba8451d8f4329a3bebfc8728ddb.png)

![](/images/scientific-python/lab-03-integration/8da3ef39d42aeeef423917da1bb6692d51d66322.png)

This is just another way of handling definite integrals- even though not recommended!

``` python
expr4 = sp.exp(x) / sp.sqrt(sp.exp(x) + 9)
intrgrnd3= sp.integrate(expr4, x)
result= intrgrnd3.subs(x,sp.log(4))-intrgrnd3.subs(x,0)
result.evalf()
```

![](/images/scientific-python/lab-03-integration/8da3ef39d42aeeef423917da1bb6692d51d66322.png)

# Improper Integrals

![CodeCogsEqn(2).png](/images/scientific-python/lab-03-integration/b6cbfec00de8e0ff93f4021b8103ad2bfd2b3892.png)

![CodeCogsEqn(4).png](/images/scientific-python/lab-03-integration/23ce735edda014e6b944428e3bac52a1ec4134c8.png)

``` python
expr6= x**6*sp.exp(-2*x)
solve6=sp.integrate(expr6, (x,0,oo))
display(solve6)
expr7= sp.sqrt(y)*sp.exp(-y**3)
solve7= sp.integrate(expr7, (y,0,oo))
display(solve7)
```

![](/images/scientific-python/lab-03-integration/03da3979ba8c32ffe0c89dddd0a808a28015b559.png)

![](/images/scientific-python/lab-03-integration/b144c5cd16030688adcd48df423358ee44f9bac9.png)

## **Unsolvable Integrals**(Analytically)

![120.34.PNG](/images/scientific-python/lab-03-integration/77253a9628a50f674f438d8bdf60a808ef8b67f5.png)

quad() function from SciPy can only handle numpy/numerical expression. Hence we defined as the function through Python's default "lambda" function.

``` python
expr5 = lambda x: np.exp(-np.sin(x))
intgrnd5= quad (expr5, 1, 2)
display(intgrnd5)
#The quad() function returns a list with error in its second element. Hence, to extract the result only we can index through the list
quad (expr5, 1, 2)[0]
```

![](/images/scientific-python/lab-03-integration/514341bcc7525179fdb11a78118d242a32f627f3.png)

![](/images/scientific-python/lab-03-integration/62557fdeb2ae2876723480c5ba843cd480e4718b.png)

However, if someone defines a mathematical expression using SymPy, he/she might not want to re-write the expression using "lambda". Fortunately, if we pass the expression to the SymPy's lambdify() function then it automatically converts to a numerical expression.

``` python
expr5= sp.exp(-sp.sin(x))
expr5= sp.lambdify(x, expr5)
ingrnd5= quad(expr5, 1, 2)
display(intgrnd5)
```

![](/images/scientific-python/lab-03-integration/514341bcc7525179fdb11a78118d242a32f627f3.png)

``` python
```
