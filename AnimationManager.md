# AnimationManager
## What is it?
First of all what is a **Manager**?
Its like a head chef; it keeps everything going and takes care of everything.

Now its literally just a **Manager** for Animations...

## Methods

<details>
<summary><h3>AnimationManager()</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Creates an animation manager that updates every 16ms (aprox 60fps)
</details>

</details>

***

<details>
<summary><h3>AnimationManager(...)</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
It creates an animation manager that updates at the rate that is specified
</details>

<details>
<summary><h4>Parameters/Arguments</h4></summary>
<ul><li>updateInterval:int - The rate in ms at which the manager updates (shorter = smoother BUT = more resources used)</li></ul>
</details>

</details>

***

<details>
<summary><h3>.start()</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Restarts the animation manager
</details>

</details>

***

<details>
<summary><h3>.stop()</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Stops the animation manager
</details>

</details>

***

<details>
<summary><h3>.animateMove(...)</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Move a JComponent with an easing
</details>

<details>
<summary><h4>Parameters/Arguments</h4></summary>

<ul>
<li>target:JComponent - The JComponent</li>
<li>toX:float - The new x</li>
<li>toY:float - The new y</li>
<li>duration:float - The duration of the animation (in seconds)</li>
<li>easing:Easing - The easing</li>
</ul>

</details>

</details>

***

<details>
<summary><h3>.animateFade(...)</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Fade an AnimatedJComponent with an easing
</details>

<details>
<summary><h4>Parameters/Arguments</h4></summary>

<ul>
<li>target:JComponent - The AnimatedJComponent</li>
<li>toOpacity:float - The new opacity (0-1)</li>
<li>duration:float - The duration of the animation (in seconds)</li>
<li>easing:Easing - The easing</li>
</ul>

</details>

</details>

***

<details>
<summary><h3>.animateScale(...)</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Change the scale of a JComponent with an easing
</details>

<details>
<summary><h4>Parameters/Arguments</h4></summary>

<ul>
<li>target:JComponent - The JComponent</li>
<li>toScaleXPercentage:float - The new x scale in DECIMAL PERCENTAGE (1 is 100%, 0.1 is 10%, so on)</li>
<li>toScaleYPercentage:float - The new y scale in DECIMAL PERCENTAGE (1 is 100%, 0.1 is 10%, so on)</li>
<li>duration:float - The duration of the animation (in seconds)</li>
<li>easing:Easing - The easing</li>
</ul>

</details>

</details>

***

<details>
<summary><h3>.animateRotation(...)</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Rotate the AnimatedJComponent with an easing
</details>

<details>
<summary><h4>Parameters/Arguments</h4></summary>

<ul>
<li>target:JComponent - The AnimatedJComponent</li>
<li>toRotationDegrees:float - The amount of degrees to rotate</li>
<li>duration:float - The duration of the animation (in seconds)</li>
<li>easing:Easing - The easing</li>
</ul>

</details>

</details>

***

<details>
<summary><h3>.getEventManager()</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Returns the event **Manager**
</details>

<details>
<summary><h4>Returns</h4></summary>
EventManager
</details>

</details>