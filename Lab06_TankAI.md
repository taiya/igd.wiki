# Introduction

In this lab you will use the provided skeleton project in lab05_TankAI. The objective of this lab is to implement a simple Finite State Machine AI. When you start the game you should have a tank which is controllable with WASD keys and the mouse. We will be adding behavior to enemy tanks to make them behave "intelligently".

Our AI tanks will be controlled by a simple Finite State Machine (FSM) with three states: patrolling, attacking, and fleeing. Each frame the tanks will perform some set of actions determined by the state they are in, and check for conditions that indicate they should change to a different state. You will need to fill in the TODOs in `TankAI.cs`.

# Patrolling

- **Objective** understand how to implement a basic behavior
- Implement ``RandomDirectionTowards()`` to generate a random direction
- Implement ``EventSwitchDirection()`` to update `patrolDirection`
- Use the ``turnToward()`` and ``moveForward()`` methods to move the enemy tanks toward `patrolDirection`
- Make the tank change its state to `Attacking` if the player is within `detectionDistance`.

The patrolling state will represent the "idle" behavior of the tanks. We don't want them to just sit motionless, so we will have them move while in this state. To achieve this we will pick a direction for them to move, and change that direction every few seconds. An easy way to get a random direction is to use `Random.insideUnitCircle`, but we don't want to pick directions that could lead the tanks to wander off the screen. To get around this we will keep generating new directions until we get one that doesn't point away from the center of the screen. This is easiest to do with a do-while loop:

    do {
        // Generate a random direction dir
    } while (Vector3.Dot (dir, target) < 0);

Now we need to make the tank actually move in this direction. You can use the `tank.MoveForward()` and `tank.TurnToward()` methods for this. Don't worry about waiting to finish turning before moving; it is fine to do both at the same time for this lab, but think about how a hierarchical state machine could accomplish this.

We also need to define when to leave the patrolling state. Write code that checks the distance between the AI tank and the player, and changes the state to attacking if it is below `detectionDistance`.

# Attacking

- **Objective** implement a simple attack behavior
- Update `attackDirection` in `EventSwitchDirection()`
- Move the tank towards `attackDirection`
- Make the tank aim towards the player
- Implement `EventFireCannon()`
- Make the state change to `Fleeing` if its `health` falls below `fleeThreshold`

When in the attacking state, we want the tanks to follow the player while periodically shooting at them. You can control the AI tank's cannon using `tank.cannon.AimToward()` and `tank.cannon.Fire()`. To follow the player, you can have the AI tank turn towards `playerDirection` and move forward, but make sure they only do this when they are at least `followDistance` from the player to avoid them all piling up in one spot.

There are two cases where we want the state to transition out of attacking: when the player is destroyed and the tank returns to patrolling, or when the AI tank is too damaged to continue fighting and flees. We don't need to handle the first case here because the game restarts when the player dies. You can check the second case by comparing `tank.health` to `fleeThreshold`.

# Fleeing

- **Objective** implement a fleeing behavior
- Update `fleeDirection` in `EventSwitchDirection()`
- Move the tank away from the player using `fleeDirection`
- Change the tank's state to `Patrolling` if it is far enough from the player

Fleeing will be similar to attacking, but moving away from the player while shooting until `detectionDistance` is reached, at which point the AI can transition back to the patrolling state.

# Responding to attacks

- **Objective** correct a flaw of the AI
- In `Tank.applyDamage()`, detect when a AI tank is under attack and call `EventAttackDetected()`
- Implement `EventAttackDetected()` to respond to the aggression

At this point you may notice that you can easily stay outside the AI tanks' detection range and shoot at them without them shooting back. Go into Tank.cs in the `ApplyDamage()` function and fill in the TODO. What should happen when you damage an enemy tank?

# AI Improvements

The AI in this lab is very basic and you will need a more advanced system for homework 2. Think about how you can extend this model to handle scene obstacles, correct aim to predict the player's movement, and move evasively.