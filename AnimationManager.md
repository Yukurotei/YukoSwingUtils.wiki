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
<summary><h3>AnimationManager(int updateInterval)</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
It creates an animation manager that updates at the rate that is specified
</details>

<details>
<summary><h4>Parameters/Arguments</h4></summary>
<ul><li>updateInterval - the rate in ms at which the manager updates (shorter = smoother BUT = more resources used)</li></ul>
</details>

</details>

***

<details>
<summary><h3>Start()</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Restarts the animation manager
</details>

</details>

***

<details>
<summary><h3>Stop()</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Stops the animation manager
</details>

</details>

***

<details>
<summary><h3>animateMove(JComponent target, float toX, float toY, float duration, Easing easing)</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Move a JComponent with an easing
</details>

<details>
<summary><h4>Parameters/Arguments</h4></summary>

<ul>
<li>target - The JComponent</li>
<li>toX - The new x</li>
<li>toY - The new y</li>
<li>duration - The duration of the animation (in seconds)</li>
<li>easing - The easing</li>
</ul>

</details>

</details>

***

<details>
<summary><h3>animateFade(JComponent target, float toOpacity, float duration, Easing easing)</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Fade an AnimatedJComponent with an easing
</details>

<details>
<summary><h4>Parameters/Arguments</h4></summary>

<ul>
<li>target - The AnimatedJComponent</li>
<li>toOpacity - The new opacity (0-1)</li>
<li>duration - The duration of the animation (in seconds)</li>
<li>easing - The easing</li>
</ul>

</details>

</details>

***

<details>
<summary><h3>animateScale(JComponent target, float toScaleX, float toScaleY, float duration, Easing easing)</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Change the scale of a JComponent with an easing
</details>

<details>
<summary><h4>Parameters/Arguments</h4></summary>

<ul>
<li>target - The JComponent</li>
<li>toScaleX - The new x scale</li>
<li>toScaleY - The new y scale</li>
<li>duration - The duration of the animation (in seconds)</li>
<li>easing - The easing</li>
</ul>

</details>

</details>

***

<details>
<summary><h3>animateRotation(JComponent target, float toRotationDegrees, float duration, Easing easing)</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Rotate the AnimatedJComponent with an easing
</details>

<details>
<summary><h4>Parameters/Arguments</h4></summary>

<ul>
<li>target - The AnimatedJComponent</li>
<li>toRotationDegrees - The amount of degrees to rotate</li>
<li>duration - The duration of the animation (in seconds)</li>
<li>easing - The easing</li>
</ul>

</details>

</details>

***

<details>
<summary><h3>getEventManager()</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Returns the event **Manager**
</details>

<details>
<summary><h4>Returns</h4></summary>
EventManager
</details>

</details>