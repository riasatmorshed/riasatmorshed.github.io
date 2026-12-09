---
title: "Lab 02 (Part 2): Maxima and Minima Within an Interval"
collection: teaching
permalink: /teaching/scientific-python/lab-02-part-2-maxima-and-minima-in-an-interval/
---

[Back to Scientific Python Class](/teaching/scientific-python/)

[Download this notebook (.ipynb)](/files/scientific-python/Lab02_Maxima_Minima_Of_A_Function_Part02.ipynb){: .btn .btn--info}

# Determining maxima-minima of a Polynomial within a given interval

This code looks for imaginary number and then append the roots to the list. Afterwards, it checks if the elements of the list is within the interval with the help of if-else statement.

``` python
import sympy as sp
from sympy import *
init_printing(pretty_print=True)

x,y,z=sp.symbols('x y z')

expr1=x**4-2/3*x**3-2*x**2+2*x

diff1=sp.diff(expr1,x)
diff2=sp.diff(diff1,x)
check1=sp.solve(diff1,x)

soln=[]
for i in range(0,len(check1)):
  if im(check1[0])!=0:
    continue
  else:
    if (check1[i]>=0 and check1[i]<=3):
      soln.append(check1[i])
    else:
      continue

if len(soln)>0:
  for k in range(0, len(soln)):
    maxmin1=diff2.subs(x,soln[k])
    if maxmin1<0:
      max=soln[k]
      maxval=expr1.subs(x,max)
    elif maxmin1>0:
      min=soln[k]
      minval=expr1.subs(x,min)
  print(f"Maxima is {maxval} and Minima is {minval}")
else:
  print('No maxima or minima is found')
```

```text
[-1.00000000000000, 0.500000000000000, 1.00000000000000]
Maxima is 0.479166666666667 and Minima is 0.333333333333333
```

# Determining maxima-minima of a Polynomial within a given interval using solveset() Function

``` python
import sympy as sp
from sympy import *
init_printing(pretty_print=True)

x,y,z=sp.symbols('x y z')

expr1=x**4-2/3*x**3-2*x**2+2*x
diff1=sp.diff(expr1,x)


check1=solveset(diff1, x, Interval(0, 3))
check1=list(check1)
# check1=solve([x >= 0, x <= 3,sp.diff(x**4-2/3*x**3-2*x**2+2*x)], x)

diff2=sp.diff(diff1,x)
soln=[]
for i in range(0,len(check1)):
  if im(check1[0])!=0:
    continue
  else:
      soln.append(check1[i])

if len(soln)>0:
  for k in range(0, len(soln)):
    maxmin1=diff2.subs(x,soln[k])
    if maxmin1<0:
      max=soln[k]
      maxval=expr1.subs(x,max)
    elif maxmin1>0:
      min=soln[k]
      minval=expr1.subs(x,min)
  print(f"Maxima is {maxval} and Minima is {minval}")
else:
  print('No maxima or minima is found')
```

```text
Maxima is 0.479166666666667 and Minima is 0.333333333333333
```

![](/images/scientific-python/lab-02-part-2-maxima-and-minima-in-an-interval/aa2fa8c98bf8360200a7eb41b3ca5e13b99b0908.png)

# To Assess Trig Function using solveset()

``` python
import sympy as sp
from sympy import *
init_printing(pretty_print=True)

x,y,z=sp.symbols('x y z')

expr1=sp.sin(x)

diff1=sp.diff(expr1,x)
#The most important line for the interval
check1=sp.solveset(diff1,x)
#The following block is for converting the set to a list. However, you may use list() function as well. 
display(check1)
```

![](/images/scientific-python/lab-02-part-2-maxima-and-minima-in-an-interval/fdb800f86b9de65d165fdbdd44045e3740bf5410.png)

# To Assess Trig Function in a Given Interval using solveset

As it is evident from the previous block that the solution returned by "solveset()" is just a symbolic statement; not a regular numerical value. Since critical points for a trig function, like, sin(x) is infinite, hence, solveset() function is not as useful of a tool here. However, there's a way out- which is, setting another parameter in the solveset(), called, "Interval".

``` python
import sympy as sp
from sympy import *
init_printing(pretty_print=True)

x,y,z=sp.symbols('x y z')

expr1=sp.sin(x)

diff1=sp.diff(expr1,x)
#The most important line for the interval
check1=sp.solveset(diff1,x,Interval(2*sp.pi, 4*sp.pi))
#The following block is for converting the set to a list. However, you may use list() function as well. 
solution=[]
for i in check1:
  solution.append(i)

diff2=sp.diff(diff1,x)
for k in range(0,len(solution)):
  maxmin=diff2.subs(x,solution[k])
  if maxmin<0:
    max=solution[k]
  elif maxmin>0:
    min=solution[k]  

maxval=expr1.subs(x,max)
minval=expr1.subs(x,min)
print(f"Maxima is {maxval} and Minima is {minval}")
print(max, min)
```

```text
Maxima is 1 and Minima is -1
5*pi/2 7*pi/2
```

``` python
```
