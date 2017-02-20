# Introduction

In this lab you will use the provided skeleton project in lab04_TankAI. The objective of this lab is to implement a simple Finite State Machine AI which is part of what you will need to do for homework 2. Also, you will see how to implement basic sound effects. When you start the game you should have a tank which is controllable with WASD keys and the mouse. We will be adding behavior to the other tanks in the scene that makes them behave "intelligently".

# Finite State Machine

Our AI tanks will be controlled by a simple FSM with three states: patrolling, attacking, and fleeing. Each frame the tanks will perform some set of actions determined by the state they are in, and check for conditions that indicate they should change to a different state. You will need to fill in the TODOs in TankAI.cs for this section.

## Patrolling

The patrolling state will represent the "idle" behavior of the tanks. We don't want them to just sit motionless, so we will have them move randomly while in this state. To achieve this we will pick a direction for them to move, and change that direction every few seconds. An easy way to get a random direction is to use `Random.insideUnitCircle`, but we don't want to pick directions that could lead the tanks to wander off the screen. To get around this we will keep generating new directions until we get one that doesn't point away from the center of the screen. This is easiest to do with a do-while loop:

    do {
        // Update patrolDirection
    } while (Vector3.Dot (transform.position, patrolDirection) > 0);

Now we need to make the tank actually move in this direction. You can use the `tank.MoveForward()` and `tank.TurnToward()` methods for this. Don't worry about waiting to finish turning before moving; it is fine to do both at the same time for this lab, but think about how a hierarchical state machine could accomplish this.

We also need to define when to leave the patrolling state. Write code that checks the distance between the AI tank and the player, and changes the state to attacking if it is below `detectionDistance`.

## Attacking

When in the attacking state, we want the tanks to follow the player while periodically shooting at them. You can control the AI tank's cannon using `tank.cannon.AimToward()` and `tank.cannon.Fire()`. To follow the player, you can have the AI tank turn towards `playerDirection` and move forward, but make sure they only do this when they are at least `followDistance` from the player to avoid them all piling up in one spot.

There are two cases where we want the state to transition out of attacking: when the player is destroyed and the tank returns to patrolling, or when the AI tank is too damaged to continue fighting and flees. We don't need to handle the first case here because the game restarts when the player dies. You can check the second case by comparing `tank.health` to `fleeThreshold`.

## Fleeing

Fleeing will be similar to attacking, but moving away from the player while shooting until `detectionDistance` is reached, at which point the AI can transition back to the patrolling state.

## Responding to Attack

At this point you may notice that you can easily stay outside the AI tanks' detection range and shoot at them without them shooting back. Go into Tank.cs in the `ApplyDamage()` function and fill in the TODO. What should happen when you damage an enemy tank?

# Sound Effects

In the Sound folder you will find two audio files: a cannon shot and a bullet impact. Add AudioSource components to the player and AI tanks, as well as their cannons, setting each to use the appropriate audio clip. Make sure that each has 'play on awake' disabled and 'spatial blend' set to 1.

![](https://github.com/ataiya/igd/blob/master/assets/audio_source.png?raw=true)

Audio source components can be triggered by calling their `Play()` methods. Fill in the TODOs in Tank.cs and Cannon.cs so that the sound effects play on cannon fire or bullet impact events.

Finally, add an AudioListener component to the player tank. This component represents the location of the player's ears in the game world. Sounds originating from sources in a particular direction from the listener will be played at a higher volume from the corresponding speaker, and sounds from further away will be more faint.

# AI Improvements

The AI in this lab is very basic and you will need a more advanced system for homework 2. Specifically, think about how you can extend this model to handle scene obstacles, correct aim to compensate for player movement, and move evasively.