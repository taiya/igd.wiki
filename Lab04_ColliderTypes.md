# Introduction

Download and open the skeleton project for this lab. When you first run the game you should see an object counter, fps counter, and HUD instructions. Play the game and try to left/right click the mouse on the game screen.

# Adding a built-in collider to an object
- **Objective** understand what a collider does.
- add a CircleCollider2D to all the Piece{1,2,3,4} prefabs
- play the game and see what happens

TL;DR: Note that right now, when you spawn objects they will not yet interact with each other or the floor. In order to make the objects interact with each other and the scene they need to have colliders. In this case, the objects are being created from prefabs so we need to add our collider components to the prefabs. The four provided prefabs can be found in the Prefabs folder in the assets panel. Start by adding a ``CircleCollider2D`` to each. **Make sure you use the 2D physics components.**

# Evaluating the performance of various built-in colliders
- **Objective** understand the computational efficiency of various collider types
- Add {circle, box, polygon} colliders to your object (at most one per shape)
- Examine the result that you see on screen for each variant
- With each type, how many objects can you insert before the FPS drops below 20?
- Can you explain the difference in overall computational performance?

TL;DR: Now that your objects can interact with each other, run the game and try spawning many into the scene (use right mouse click). Take note of how many objects it takes to make the fps drop below 20 when using the **circle** colliders. Now add **box** colliders to the objects. Make sure to uncheck the circle colliders so that both aren't used at the same time, But don't delete them as we will need them later. Again, see how many objects can be added to the scene before seeing the same reduction in performance. Finally, repeat the process with **polygon** colliders. What difference do you notice between the performance of the different types? How accurately does each type behave?

# Manual Collision Resolution
- **Objective** disable Unity's built-in colliders and implement our owns.
- Disable all the colliders you had previously added (as you will write your own)
- Add the ``CustomCollider.cs`` from the scripts folder to each of the prefabs
- continue to the subsections below

## Resolution of object/floor interaction (and detection)
- **Objective** modify the physics so that object interact with the floor (but not between each other)
- Modify the object's _position_ and _velocity_ to resolve the (potential) collision with the floor
  - hint: assume the floor is along the line y=0
  - hint: recall the object position is available via ``transform.position.y``

TL;DR: In the section ``TODO(Detect and resolve floor collisions)``, write an if statement which checks if the circle has collided with the floor at y = 0. The floor is static and cannot move. We move the object up so it is _just_ touching the floor, and calculate an impulse that will reverse the _vertical_ component of the object's velocity (and scale it slightly to account for inelastic collision with a coefficient ``cor`` in the range (0,1) ).

### Solution 
```
if (transform.position.y < radius) {
    transform.position += Vector3.up * (radius - transform.position.y);
    v.y = -v.y * cor;
    rigidbody.velocity = v;
} 
```
An equivalent way of writing this effect using Unity's built in _Impulse_ is:
```
if (transform.position.y < radius) {
    transform.position += Vector3.up * (radius - transform.position.y);
    Vector2 impulse = (1 + cor) * Vector2.up * Mathf.Abs (rigidbody.velocity.y) * rigidbody.mass;
    rigidbody.AddForce (impulse, ForceMode2D.Impulse);
}
```

## Resolution of object/object interaction 
- **Objective** resolve object-object collisions manually
- teleportation: move each circle away by half the overlap magnitude
- impulse: see the lecture slides for the formula for quasi-elastic collision

TL;DR: In the ResolveCollision function you will need to add code that teleports collided objects to prevent them from overlapping, and applies an impulse to each to that changes their direction of motion and satisfies conservation of momentum. A single call to ResolveCollision should only act on the object it was called on, not the _other_ object (as it will be called twice for each colliding pair). The **teleportation** is simple because we only consider circle-circle collisions. Simply move each circle away from the other by half the amount the circles overlap by. Recall that teleportation can be achieved by updating the value in `transform.position`. The **impulse** can be calculated from the change in velocity caused by the collision. This value depends on the masses and velocities of both objects as well as the coefficient of restitution which determines how well the collisions conserve energy. A COR of 1 indicates complete conservation of energy and gives very bouncy collisions, while a COR of 0 gives 'sticky' collisions. You can apply the collision as a discrete change in momentum with the AddForce method.

### Solution
```
void ResolveCollision(CustomCollider other) {
   // Teleportation
   var distance = (transform.position - other.transform.position).magnitude;
   var teleportAmount = (radius + other.radius - distance) / 2;
   transform.position += (transform.position - other.transform.position).normalized * teleportAmount;
   
   // Impulse
   var m1 = rigidbody.mass;
   var m2 = other.rigidbody.mass;
   var v1 = rigidbody.velocity;
   var v2 = other.rigidbody.velocity;
   var deltaV = (cor * m2 * (v2 - v1) + m1 * v1 + m2 * v2) / (m1 + m2) - v1;
   rigidbody.AddForce(m1 * deltaV, ForceMode2D.Impulse);
}
```

# (Optional) Manual Collision Detection
- **Objective** manually implement collision detection between spheres
- set overrideDetection to true;
- edit the content of ``if(overrideDetection){...}``
  - detect if this circle overlaps another one
  - call ``ResolveCollision(..)`` on the pair

TL;DR: Similarly to what you did for the floor, you can also implement collision detection between circles. To do so, tick the ``Override Detection`` flag of the CustomCollider component for each prefab, then fill out the last ``TODO(resolve any collisions manually)`` section. For each possible pair, you need to check whether the circles are overlapping, then call ResolveCollision on each with the other as an argument. Once you get this working, check again to see how many objects it takes to get the fps below 20. What is different between this algorithm and the built-in collision detection that makes it so much slower?

### Solution
```
foreach (var other in otherColliders) {
   var distance = (transform.position - other.transform.position).magnitude;
   if (distance < radius + other.radius) {
      this.ResolveCollision (other);
      other.ResolveCollision (this);
   }
}
```
# (Optional) Editing the built in colliders
- **Objective** tweak the collider associated to an object
- remove CustomCollider and any other Collider from your prefabs
- add a PolygonCollider to the prefabs, open the ``edit collider`` window
- tweak the collider polygon to tightly fit it around the game object
- play the game, and observe the changes in collision behavior

TL;DR: You can edit the prefab assets directly, but it may be easier to edit them as instantiated objects in the scene so that you can see the outlines of the colliders. To do this, drag the prefab you want to edit into the scene. The created game object should have a blue highlighted name in the scene hierarchy. Once you have added the collider components you can edit their parameters visually by pressing the _edit collider_ button.

![](https://github.com/ataiya/igd/blob/master/assets/edit_collider.png?raw=true)

This control allows you to fit the collider to the object.
Try to fit the circle colliders to the sprites as closely as possible.

![](https://github.com/ataiya/igd/blob/master/assets/edit_collider_2.png?raw=true)

Once you have made your changes to this object press the _apply_ button in the inspector, then delete the object.
The changes you made will be saved to the prefab.

![](https://github.com/ataiya/igd/blob/master/assets/apply_prefab.png?raw=true) 