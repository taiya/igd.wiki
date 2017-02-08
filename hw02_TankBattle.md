# The Game

In this homework you will create a 2.5D tank battle game similar to [Tank Hero](https://youtu.be/jJIYF7aCtPM) where the player controls a tank with the objective of destroying as many AI controlled tanks as possible. Gameplay should take place on a 2D plane but use 3D graphics. The 3D tanks may be constructed as a hierarchy of boxes; custom meshes are not required for the basic part of the assignment. The AI tanks should behave intelligently and aim at the player correctly, taking into account parabolic motion of the projectile.

The play area should contain obstacles that block bullets and tank movement, and should respawn AI tanks as they are destroyed.

You are provided with a basic starter project in the folder hw02_TankBattle that contains a scene setup with a floor, camera, and tank prefab to which you can add animation and behavior.

# Grading Rubric

#### The core tasks are as follows:
Task | Percent Value
--- | ---
Implement player tank movement and firing with mouse for aiming, and keyboard for moving | 15%
Implement FSM for AI tank behaviour (states for patrolling, attacking, fleeing) | 20%
Play appropriate audio clips for game events (cannon firing, explosions, etc.) | 10%
Include particle effects for cannon firing (sparks), explosions (debris), and movement (dust) | 10%
Include dynamic lighting for explosions and tank headlights | 10%
Live demo of the game | 5% 
--- | ---
Total | 70%

#### The last 30% of your grade will come from any combination of the below:
Task | Percent Value
--- | ---
(Recommended) More nuanced AI Behaviour with Hierarchical State Machine | 15%
(Easy) Make tank turrets move slowly to track the mouse/player rather than rotating instantly | 5%
(Easy) Allow input from a controller (xbox, ps4, etc.) | 5%
(Easy) Use meshes for the tanks rather than boxes | 10%
(Intermediate) Allow different camera views (First Person, Third Person, etc.) | 15%
(Intermediate) Smooth camera motion between views | 10%
(Intermediate) Show a minimap | 15%
(Difficult) 3D height map terrain with accurate effects of slope on tank orientation and bullet trajectory | 20%
(Difficult) Make explosions and bullet impacts affect 3D terrain height map | 20%
(Difficult) Add dynamic behaviour to scene obstacles (doors, traps, etc.) | 20%