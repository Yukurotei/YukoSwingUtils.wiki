# Event
## What is it?
You tell it to run at a specific time and it will run.
## Methods

<details>
<summary><h3>Event(...)</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
It creates an event with the time to trigger and the action to run.
</details>

<details>
<summary><h4>Parameters/Arguments</h4></summary>
<ul>
<li>triggerTime:float - How long after the program starts the event runs (in seconds)</li>
<li>action:Runnable - The action</li>
</ul>
</details>

<details>
<summary><h4>Example</h4></summary>

```java
AnimationManager animationManager = new AnimationManager(); //Example initialization of AnimationManager

animationManager.getEventManager().addEvent(new Event(1.5f, () -> {
    System.out.println("Event triggered at 1.5 seconds!");
}));
```
After 1.5 seconds...
```
----Console----
Event triggered at 1.5 seconds!
```
</details>

<details>
<summary><h4>Precaution</h4></summary>
<strong>EVENTS ARE MULTI-THREADED</strong>, sooo have fun.
</details>

</details>

***

<details>
<summary><h3>.hasBeenTriggered()</h3></summary>

<details>
<summary><h4>What it does</h4></summary>
Returns if the event was triggered or not
</details>

<details>
<summary><h4>Returns</h4></summary>
boolean
</details>

</details>