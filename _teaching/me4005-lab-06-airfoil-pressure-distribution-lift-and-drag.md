---
title: "Lab 06: Airfoil Pressure Distribution, Lift and Drag"
collection: teaching
permalink: /teaching/me-4005/lab-06-airfoil-pressure-distribution-lift-and-drag/
---

[Back to ME 4005 made-easy notes](/teaching/me-4005/)

**Prepared by:** Md Riasat Morshed Khan

**Edited by:** Dr. Matt Nowinski

# Pre-Prelab

I would like to see this Lab 06 in two parts. One is

1.  Creating an airfoil and 3D printing and so on

2.  Doing the experiment

Let’s address the first part here. In the Solidworks tutorial, Bharat went through pretty much every details. However, he started off with an airfoil profile. To make your life a bit easier, I will describe how to generate that airfoil profile itself because I experience some pitfalls that you might fall into. So here it goes:

1.  You can generate your airfoil coordinates any way you like, but here I am advising you to not just use airfoiltools but also to use this [NACA 4 digit airfoil generator (NACA 2412 AIRFOIL)](http://airfoiltools.com/airfoil/naca4digit). As you can predict, this is only applicable for NACA 4-digit airfoil. But to get you habituated with the process, let’s follow this only.

2.  There you can specify Max Camber (%), Max camber position (%), Thickness (%)- which essentially constitutes the nomenclature of NACA 4-digit airfoil. You can pick any \# of points you like. But…but… remember to click the **“Close Trailing edge”** option on!

3.  A .dat file containing your coordinates will appear here. You copy-paste into an excel sheet.

4.  Now in the excel sheet, go to Data tab, select ‘Text to Columns’. Use the ‘delimited’ options. Click Next. As delimiters, use ‘tabs’ and ‘spaces. That will split up your x and y coordinates into 2 columns. Add another column just beside that for z coordinate with 0s.

5.  Remember to multiply all the elements by chord length. Because you imported nondimensional parameters, which is, x/C where C stands for chord length. Therefore, you need to multiply everything by C, which is, for our case is 4.5 inches.

> You can refer to [this video](https://www.youtube.com/watch?v=aT9z-D_dwU4) for a demonstration. However, mind you, there are some steps which the video did not include and some steps that I did not mention, like, how to import that into Solidworks. The video did a great job in explaining the subsequent steps.
>
> Remember to change your units to “**IPS”** in Solidworks. You find them in the bottom right of the screen!
>
> **Advise 01:** If you did not use Solidworks before or not comfortable with be very very sure of the “Convert Entities” concept. It will free you of loads of troubles!
>
> **Advise 02:** Try to perform the airfoil design having someone experienced in Solidworks by your side. Because “Convert Entities” and such concepts if you are not familiar with them can make you suffer unnecessarily.
>
> Another reason is they might provide you with some keyboard shortcuts, like using space that might help you draft the drawing in great deal!
>
> I would conclude this section by saying, if you are being more adventurous, feel free to check out ‘Josh The Engineers’ [Panel Methods - YouTube](https://www.youtube.com/playlist?list=PLxT-itJ3HGuUDVMuWKBxyoY8Dm9O9qstP) playlist. There he did some pretty cool stuff with UIUC Airfoil database and using MATLAB script to import the coordinates. But remember to convert the nondimensional coordinates into inches by multiplying with chord length ($$C$$).

# Solidworks 

1.  After you import a curve and started sketching on the front plane, this is what it looks like:

![](/images/me4005/lab06/image1.png)

Fig. 1: Before Applying “Convert Entities”

![](/images/me4005/lab06/image2.png)

Fig. 2: After Applying “Convert Entities” on the Curve

This shadow region is your indication that you are good to go.

2.  Now remember this is the ‘Mid Plane’ of the airfoil that you just drew. I will explain what that means:

![](/images/me4005/lab06/image3.png)

Fig. 3: Extruding with respect to the “Mid Plane”

Now, the point I am trying to make is, you sketched on the “Mid Plane” of the airfoil as denoted by light blue color. And you have another two planes (after extruding) on both the direction, right? Let’s call the front plane as “Front Plane”. **This distinction is very very important!**

By the way, after you did “convert entities” to the curve on the “Mid Plane”, you need to “Exit Sketch” and then go to Features\>Extrude Boss

![](/images/me4005/lab06/image4.png)

Fig. 4: “Exit Sketch” Demonstration

3.  Now you go to the Front Plane\>Edit Sketch (Remember which plane is this? This is our “Midplane of the Airfoil”. Refer to **Fig. 3**). You are sketching on the “Mid Plane”.\
    Let me tell you a very weird and interesting fact about Solidworks if you have not worked with it before. Which is, the new sketch you are drawing on “Front Plane” (Solidworks Nomenclature)/”Airfoil Mid Plane (Our Nomenclature)”, this is completely new sketch.\
    You might think the previous sketch on our midplane and this new sketch are the same. But they are not! That’s why if you would like to use anything of the previous sketch to the new sketch, you need to convert entities!\
    If you don’t do “Convert Entities” on the new sketch, your point might not snap properly and later lead to weird stuff! So better convert entities and keep following Bharat’s tutorial.\
    How would you know if your convert operation is successful? Refer to **Fig. 5** and **Fig. 6**:\
    \
    ![](/images/me4005/lab06/image5.png)

Fig. 5: Before Applying Convert Entities, the selected curve is BLUE

![](/images/me4005/lab06/image6.png)

Fig. 6: Before Applying Convert Entities, the selected curve is BLACK

**This black line is your sanity check if convert entities worked!**

4.  Now I am supposed to draw a perpendicular line to the curve, right? And mind you, you are working on the “Mid Plane of Airfoil”. But before that, you need to create a reference plane.\
    Again, you need to “Exit Sketch” first. Only then you can create reference plane.\
    After exiting the sketch, select the line first:\
    ![](/images/me4005/lab06/image7.png)

Fig. 7: Selecting the line for creating Reference Plane

Now, click on the “Second Reference” first. Then select your “Front Plane”/“Mid Plane”.\
![](/images/me4005/lab06/image8.png) ![](/images/me4005/lab06/image9.png)

Fig. 8: Creating Reference Plane

Now, you will be sketching on the “Reference Plane”. So essentially you will be sketching on the tilted reference plane. So again, to use anything you drew in other sketches has to be “Converted”. Right click the newly created plane and select “Edit Sketch”.

Mind you, you are now on “Reference Plane”. Therefore, the perpendicular line you drew on a previous sketch looks “grey”- not black, meaning, you have to “Convert Entities”.

![](/images/me4005/lab06/image10.png)\
Fig. 9: Grey Colored Line Since They are on Different Sketch

![](/images/me4005/lab06/image11.png)

Fig. 10: The Black Perpendicular Line Appeared after I “Converted”

Now, you can draw another perpendicular line up to the “Front Plane”. Question for you, which plane are on right now? Answer: Reference Plane we just created.

5.  Now, we have to create a circle on the “Front Plane”. For this, what I noticed is “Convert Entities” might misbehave (which Bharat faced too in the video)! So, you better press “Spacebar” and select the front plane. Refer to **Fig. 11:**

> ![](/images/me4005/lab06/image12.png)
>
> Fig. 11: Adjusting View
>
> ![](/images/me4005/lab06/image13.png)
>
> Fig. 12: Adjusted View
>
> From there you can find the point to draw the circle. But before drawing the circle, you need to select the plane first. And that plane is not “Mid Plane”, it’s the front plane! So, do not “Edit Sketch” on Front Plane in Solidworks because that’s our airfoil’s “Mid Plane”, right? So you have sketch on airfoil’s “Front Plane”.\
> ![](/images/me4005/lab06/image14.png)
>
> Fig. 13: Selecting the Front Plane
>
> Now, you have created a profile on the “Front Plane” and a line that goes from airfoil’s “Front Plane” to airfoil’s “Mid Plane”.\
> By the way, don’t forget to “Fillet” on Step \#4. I forgot to do that and went back to the same sketch I drew this line on. And then did filleting! Refer to Fig. 14
>
> ![](/images/me4005/lab06/image15.png)
>
> Fig. 14: Went to the “Reference Plane” sketch and “filleted” the lines

6.  Well, we are good for “Swept Cut”. But remember to “Exit Sketch” if any sketches are open. Refer to **Fig. 4.**\
    However, if you don’t see something like **Fig. 15,** with a circled path (yellow circle and pink line), you made a mistake. Better fix it now, because here everything goes downstream, even your errors!

![](/images/me4005/lab06/image16.png)

Fig. 15: Before the “Swept Cut”

Well…well…well… That’s basically all that I had to tell you- even the tiniest details. The rest is the same. Just follow Bharat’s video!

# Prelab 

All the materials in the prelab seem pretty intuitive to me! However, I would like to point out that I think it is a bit counterintuitive. So here it goes:

1.  You might notice that in the solution, for the voltage divider rule the equation is as follows:

    $$
    V_{out} = \frac{R_{2}}{R_{1} + R_{2}}V_{in}
    $$

    Question might arise if the numerator should be $$R_{1}$$. But think of it this way, The $$R_{1}$$ will cause some voltage drop there and effectively, you will be getting $$V_{in} - V_{R_{1}} \times I_{total}$$. So better use $$R_{2}$$ to know directly the “output voltage”.

2.  Secondly, you don’t have to worry about the following **Fig. 16** at all! Because some TA graciously helped to build the circuit already so you are good.

![](/images/me4005/lab06/image17.png)

Fig. 16: The Circuit You WERE supposed to build- but not anymore!

The rest, to me, is pretty straightforward! And grading student’s drawing is again, straightforward. Dr. N will provide the list you need to step through. You do that and you are good to go!

# Lab

Well…well…well… Now comes the time to get hands dirty on real world stuff!

## Pressure Sensor Calibration

### Step 4 of the Lab Document

As I mentioned in the prelab that neither you nor the students are required to built the “Voltage Divider Circuit”. It is already built for you. Refer to **Fig. 17**

![](/images/me4005/lab06/image19.svg)

Fig. 17: Voltage Divider Circuit

As you can see there are two sets of wires coming out of it. The reason is you need to power the circuit, right? The pink and yellow goes to the DAQ (first 2 terminals on green daughter board- just like you have been doing for all other labs) and the black and red goes to the GND and 5V ports. For the connection, refer to **Fig. 18.**

However, I don’t know what and how “safety diode” is contributing to it- catch Dr. N about this! Also, I labelled the pictures to show how the sensor and tubes and the wires and they are all coming along. By the way, you don’t need to worry about the plus-minus port of pressure tubes because on the right picture of **Fig. 17,** the TAs did an amazing job to show you exactly what polarity it is. Kudos to them!

![](/images/me4005/lab06/image21.svg)

Fig. 18: Connection of the Pressure Sensor Circuit to the DAQ

As Bharat pointed out in one of our conversations, and I am quoting him, “Could also connect the 5V and gnd pins like in the previous labs to the last two terminals on the green daughter board and to power the circuit, "enable heater" on the GUI. These are all equivalent.”

### Step 5 through Step 9 of the Lab Document

I am showing you the representative manometer picture and would go on to discuss some of the precautionary measures. Refer to Fig. 19

![](/images/me4005/lab06/image23.svg)\
Fig. 19: Pressure Calibration Connection (For Pressure & Voltage Measurement Table)

Important to note that, the “High” labelled tube will be connected to the + tube of the built-in circuit and the “Low” labelled tube of the manometer will just hang in the air. The knob is circled to show you that this is your friend to level the 0 line of the manometer.\
However, sometimes once you squeezed it up to, say, 2inches of water and when you released the pump, it is not coming back, then you may try decouple to bottom-left circled area so that the water level goes back to 0inch water level.

## Airfoil Static Pressure Distribution Measurements

Now, if you are somehow struggling with pitot tube concept, just watch this animation: [Link to the Animation](https://youtu.be/3zEdtkuNYLU?si=eKxDtUUiF9a_jiXN).

Anyway, I would like to emphasize the fact that pitot tube is serving only the purpose of measuring velocity by the following equation:

$$
U = \sqrt{\frac{2\left( p_{3} - p_{4} \right)}{\rho}}
$$

And how are you going to do that? Refer to **Fig. 20** for guidance:

![](/images/me4005/lab06/image24.jpeg)

Fig. 20: Pitot Tube with Voltage Divider Circuit

Take note of the polarity of tubes, meaning, which +/- side connected to which part of pitot tube- this is not mandatory- just for you to get positive $$p_{3} - p_{4}$$ value. Nothing serious!

The rest is well-detailed in the Lab document and Bharat has a demo video on how you would go about attaching the printed airfoil to the wind tunnel section.

Refer to **Fig. 21** to see how airfoil is connected to the DAQ while the airfoil is attached to the wind tunnel (well, **Fig. 21** is not while the airfoil is connected to the tunnel, but at least you get the idea)

![](/images/me4005/lab06/image25.jpeg)

Fig. 21: Airfoil Connection w/ Circuit

I would like to point out that the $$-$$ve pressure tube, as red circled, again, is not connected to anything- don’t need to freak out- this is how it is!

##  Airfoil Drag and Lift Coefficient Calculations

For Table 3, to calculate drag and lift forces, you need to evaluate local distance, $$l_{i}$$, angle $$\theta_{i}$$. I am copy-pasting Bharat’s comment on how to calculate $$l_{i}$$:

*Step 1: Create reference splines from one pressure tap hole on the airfoil profile to the next. There should be 6 of these: p0-ps1, ps1-ps2, ps2-ps3, p0-pp1, pp1-pp2, pp2-pp3. In all of this case, creating the spline is done by converting the airfoil profile to a sketch, and using the trim tool to remove the unnecessary sections.*

*Step 2: Use the Insert \> Reference Geometry \> Point feature to insert points at the midpoints of these respective splines. When locating the point, there is an option to select the spline, and place the point at 50% length along the curve.*

*Step 3: Create new splines that connect these points to each other to sketch the local distance. *

$$l_{0}$$ *: connect point 1 and point 4,*

$$l_{s1}$$ *: connects point 1 and point 2...and so on. *

*Note that l_s3 will connect point 3 and the trailing edge, and l_p3 connects point 6 to trailing edge.*

*Step 4: Within one of the local distance sketches, select the sketched spline, and use the Measure tool under Evaluate \> Measure to measure the arc length. Repeat the steps for all 6 local distances. *

And I am concluding by saying that static pressure column will be ambient pressure for all cases, right!
