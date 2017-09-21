![](https://github.com/ataiya/igd/raw/master/assets/lab2.gif?raw=true)

# Pre-Lab work:
The following things are expected from the students before coming into the lab.
* We recommend reading this material before the lab, and to have completed lab 1.
* Remember that if you don't complete the work by the end of lab session, you need to complete it within two weeks.
* Print out this page and bring it to the lab.

# Hierarchy Window / Scene Graph
In the previous lab, you got some hands-on experience with Unity Software. In that lab, we mentioned the recommended practices for organizing your projects in Unity, Scene Hierarchy, Inspector, MonoDevelop, writing and debugging C# scripts. The hierarchy view essentially functions as a Scene Graph.

To understand the Scene Graph, let's take the example of a tank. The tank is made is several parts that can move relatively to each other. For instance, the turret can rotate without the body, but when the body moves forward, the turret moves as well. This can be seen as a hierarchy where the tank's body is the parent of the turret. It means that the transform of the tank's body affects the the turret's transform but not vice versa.
 
In Unity, every GameObject possess a world-space position and a local-space position, contained within the GameObject's Transform component. The local-space coordinate is the GameObject's location relative to its parent. The same goes for the GameObject's local and global rotation, as well as its scale.

# Using a Parent-Child Relationship

Use the work you completed in Lab01 as a starting material.
* Remove the Tank gameObject that you created in the previous lab.
* Download the following sprites [TankBody.png](https://github.com/ataiya/igd/blob/master/assets/TankBody.png?raw=true)
 and [TankTurret.png](https://github.com/ataiya/igd/blob/master/assets/TankTurret.png?raw=true) (found in assets/) and import them into Unity.
* Create 2D sprites by drag-n-dropping them from the Assets window to the Hierarchy. Drop the turret object on the body object to make it its child. If the turret appears below the body, adjust its "Order in Layer" property in the Inspector.
* Move the body object (press W to enable the translation gizmo). The turret should move as well.
* Rotate the turret object (Press E to enable the rotation gizmo). The body does not move but the center of rotation of the turret is off.
* Fix the center of rotation by selecting the TankTurret Sprite in the Assets window and adjusting the pivot property in the Inspector window. You can click on Sprite Editor for an intuitive UI. Make sure the selected rotation mode is Pivot and not Center, above the Hierarchy window.
* Integrate the C# script `TankMovement.cs` from previous lab to TankBody gameObject. Save the scene and test to make sure that everything is working fine.
* Now create a new C# script called `TankTurret.cs`. In its update function we want to rotate the sprite using the Q and E keys. This will be more or less the same as the code we used to turn the tank with A and D, so refer back to the TankMovement class if you can't remember how it was done.
* Try pressing play. You should notice that the TankTurret turns with the TankBody when pressing A and D. When pressing Q and E only TankTurret rotates. Turning the TankBody and TankTurret at the same time will allow you to turn the TankTurret faster.

# Prefabs
Unity allows you to save a gameObject and all of its children as a "prefab" asset. This will allow you to save an object and all its children in its current state in the asset view.

You can create a prefab using the following steps:
* Select the root of the gameObject you want to save (here, it is TankBody) and drag it to the asset view.
* The tank object's name is dark blue in the hierarchy view, showing that it's a saved prefab. 
* Drag-n-drop the newly created prefab to the scene view to instantiate it.

**Note**: If you select your tank gameObject in the hierarchy you should see Prefab at the top of the Inspector. Whenever you make changes to an instance of a prefab, you can propagate these changes all other instances by clicking on Apply.

Prefabs can be used for creating the objects that appear in several instances, e.g. enemies in a classic game level.

# Shooting Using Prefabs

Now it is time to introduce some action in the game! We have to spawn bullets in the scene based on the player's input.

* Create a new C# script called `BulletBehavior`. In the Update() function, add the following line:
```
transform.position += transform.up * 10.0f * Time.deltaTime;
```

What is the above line of code doing? You're adding a value to transform.position, which is of type Vector3. This value is transform.up, a vector of length one which is the object's relative up direction (changes with object rotation). Then we scale that unit vector by bullet speed and account for deltaTime.

* Use the sprite [SPShot.png](https://github.com/ataiya/igd/blob/master/assets/SPShot.png) (found in assets/) and create a new 2D Sprite with it (you can simply drag-n-drop it in the scene).
* Save it as a prefab and delete the copy of it in the scene.
* To spawn the bullet, we'll be heading back to our TankTurret class file.
* Create a `public GameObject bullet` field for the prefab we'll be instantiating. Assign it by drag-n-dropping the Bullet prefab in the bullet field of the turret (in the Inspector).
* Finally, we need to add the code to fire a bullet when the space bar is pressed. Rather than using `Input.GetKey()` which tells you whether a key is currently pressed down, we only want to fire one bullet per press. Use `Input.GetKeyDown()` instead:

```
if (Input.GetKeyDown(KeyCode.Space))
{
	GameObject prefab = Instantiate(bullet, transform.position, transform.rotation);
}
```

So when space is hit, we're calling a Unity function `Instantiate(GameObject, Vector3, Quaternion)`, where the GameObject parameter is what we're instantiating, and the Vector3 and Quaternion are the position and rotation we want to initialize the object with (for now, we use the turret position/rotation).
* Press play. Your tank should now be able to shoot off bullets.

**Note**: Notice that bullets are not coming out from the cannon endpoint (it's obvious if you rotate your turret while shooting). Modify the second parameter of Instantiate() to correct this problem. An alternative solution is to add a child object on the tip of the cannon sprite.

# Memory Management
Go to Unity and hit Play. Press the Space bar several times. Notice that the bullets are generated as expected but they keep on accumulating in your scene even when they move out of your scene (see the hierarchy). It is unnecessary to store objects that are not used anymore and the memory of the computer can end up full.
* Destroy for the bullet instance a few seconds after it is fired.

```
if (Input.GetKeyDown(KeyCode.Space))
{
	GameObject prefab = Instantiate(bullet, transform.position, transform.rotation);
	Destroy(prefab, 3);
}
```
