# Pre-Lab work:
The following things are expected from the students before coming into the lab.
* [Mandatory] Complete the Lab 0.
* [Advised] Read this material before coming into lab.
* [Grading] Remember that if you don't complete the work by the end of lab session, you need to complete it before the next lab session starts!

# Hierarchy Window / Scene Graph
In the previous lab, you got some hands-on experience with Unity Software. In that lab, we mentioned about various types of layouts (Window -> Layouts -> ...), the recommended practices for organising your projects in the Unity, Scene Hierarchy, Inspector, MonoDevelop, writing and debugging C# code. The hierarchy view essentially functions as a Scene Graph.

To understand the Scene Graph, let us go with the example of [Solar System](https://r4ghu.github.io/SolarSystemUnityTest/). The Moon revolves around the Earth and the Earth revolves around the Sun. All the Moon, Earth and Sun rotate around themselves. For simplicity, assume that Sun is stable at a fixed position (the origin) in the galaxy(global coordinate space). The Earth is revolving around the Sun (the origin). So the position of the earth is changing over time in the global coordinate space. Now, the moon has to revolve around the Earth. So, the point around which the moon rotates actually changes over time w.r.t global coordinate space, but it is a fixed position w.r.t moon's local coordinates (per say, it is the origin for moon's revolution). And the transformation of the Earth (parent) also has some affect on the transformation of the Moon (child).
 
In Unity, every GameObject possess a world-space position and a local-space position, contained within the GameObject's Transform component. The local-space coordinate is the GameObject's location relative to its parent. The same goes for the GameObject's local and global rotation, as well as its scale.

**Try doing**: GameObject -> Create Empty Child in the editor twice. You should have two empty game objects (possessing nothing other than a transform) with one as a child to the other. Briefly try moving and rotating them to see how they behave.

# Using a Parent-Child Relationship
The very simple analogy for parent-child relationship is to make an object stick to another object as it moves around. In our case, we're going to use this relationship to fix the TankTurrent to the TankBody.

You can use the work you completed in Lab00 as a starting material for Lab01. 
* Remove the Player gameObject that you created in the previous lab.
* Download the following sprites {TankBody.png, TankTurrent.png} and import them into Unity.

![Tank Body](https://github.com/ataiya/igd/blob/master/assets/TankBody.png)

![Tank Turrent](https://github.com/ataiya/igd/blob/master/assets/TankTurrent.png)

* Create the player gameObject with the TankBody sprite. Now make another gameObject using TankTurrent sprite.
* In the hierarchy view, drag and drop the TankTurrent gameObject onto the TankBody gameObject to make it a child of TankBody. 
* Integrate the C# script `TankMovement.cs` from previous lab to TankBody gameObject. Save the scene and test to make sure that everything is working fine.
* Now create a new C# script called `TankTurrent.cs`. In its update function we want to rotate the sprite using the Q and E keys using a public float swizzleSpeed. This will be more or less the same as the code we used to turn the tank with A and D, so refer back to the TankMovement class if you can't remember how it was done.
* Try pressing play. You should notice that the TankTurrent turns with the TankBody when pressing A and D. When pressing Q and E only TankTurrent rotates. Turning the TankBody and TankTurrent at the same time will allow you to turn the TankTurrent faster.
**Note**: The TankTurrent is not a symmetrical object to rotate it about its default pivot point (centre). Can you do some hack to rotate the TankTurrent in a more realistic way. [Hint: Check `Pivot` option in the Sprite's Inspector.] 

# Prefabs
Unity allows you to save a gameObject and all of its children as a "prefab" asset. This will allow you to save an object and all its children in its current state in the asset view.

You can create a prefab using the following steps:
* Select the root of the gameObject you want to save (here, it is TankBody) and drag it to the asset view.
* Your TankBody's name should become blue in the hierarchy view, showing that it's a saved prefab. 
* If you ever create a new scene, you can drag the prefab out from the asset view into the scene to create a new copy of it.

**Note**: If you select your TankBody gameObject in the hierarchy you should see a thin bar at the top of the Inspector which has three buttons "Prefab: [Select] [Revert] [Apply]". Whenever you make changes to this gameObject, click "apply" and the prefab asset will update to any changes made on the cloned copy in your scene.

Besides saving your data, prefabs can also be used for creating the "prototype" objects that you can spawn clones during the game play.

# Shooting Using Prefabs
Now it is time to introduce some action in the game!
* Download the following Bullet sprite and create a new gameObject with it.
![Bullet Sprite](https://github.com/ataiya/igd/blob/master/assets/SPShot.png)
* Save it as a prefab and delete the copy of it in the scene.
* Now we have to spawn bullets in the scene based on the player's input which are not present in the scene initially.
* Create a new C# script called `Bullet.cs`. Give it a `public float bulletSpeed` parameter and then in update add the following line:
```
transform.position += transform.up * bulletSpeed * Time.deltaTime;
```
What is the above line of code doing? You're adding a value to transform.position, which is of type Vector3. This value is transform.up, a vector of length one which is the object's relative up direction (changes with object rotation). Then we scale that unit vector by bullet speed and account for deltaTime.

* To spawn the bullet, we'll be heading back to our TankTurrent class file.
* Beside our `public float swizzleSpeed` we'll want a `public GameObject bullet` field for the prefab we'll be instantiating.
* Next we want to go to TankTurrent and add a new input: the spacebar. Rather than using `Input.GetKey()` which tells you whether a key is currently pressed down, we only want to fire one bullet per press. Ergo, use `Input.GetKeyDown()` instead. The code looks like this:
```
if (Input.GetKeyDown(KeyCode.Space))
{
	Instantiate(bullet, transform.position, transform.rotation);
}
```
So when space is hit, we're calling a Unity function `Instantiate(GameObject, Vector3, Quaternion)`, where the GameObject parameter is what we're cloning, and the Vector3 and Quaternion are the position and rotation we want it to spawn at.
* Make sure your bullet speed isn't 0 on your bullet prefab and press play. You should see your tank driving around and shooting off bullets.

**Note**: You can observe that the position where bullets generated in your scene is not from the desired position! Try to find out the reason behind this and do some hack to spawn bullets from the corner of the TankTurrent instead of generating it from its centre (Hint: You might need to add a child object to TankTurrent and do some edits to the code in `TankTurrent.cs`). [Additional] Also play with the Particle Effects and add some effects that generate like a small blasting effect when ever you fire the bullets from the TankTurrent. 

# Memory Management
After doing all the above stated tasks, go to Unity and hit game play. Start pressing the Space bar continuously. You can observe that the bullets are generated as expected but they keep on getting accumulated in your scene even when they move out of your scene. It is unnecessary to store an object in your game if it is no more needed. Create a timed object destructor for the bullet object that destroys the bullet after a specific time it gets generated.([HINT](https://forum.unity3d.com/threads/add-and-remove-components-by-scripting.33039/))

# Counting Shots with UI
In this section, let us tinker with the UI part of the games.
* In the hierarchy window, click on Create -> UI -> Text. It will generate two objects named Canvas (with a child object named Text) and a EventSystem. Check the Unity Documentation, to learn more about their capabilities. 
* Now go to Inspector View for the Text object. 
* In the Rect Transform component, click on Anchor Presets. It will show a pop down with all possible anchoring positions for the Text in your UI. 
* Now press Shift+Alt and click on the position where you want to see your text in the UI.
* Now go to Text component and do some of the following changes: Text (Bullets: 0), Font Style (Bold), Font Size (25), Alignment (Centre, Centre), Horizontal Overflow (Overflow), Vertical Overflow (Overflow), Color (White). You are encouraged to play with those settings and for details you can read Unity's documentation.
* **Changing UI Text through script**: For this part, you need to edit the code in the `TankTurrent.cs`. Add an integer for bullet count which will increment by one upon firing a bullet. Add a variable referring to the gameObject Text. In the Update() function, add a line of code that will refresh the text in the UI's Text object for every frame. 

**Demo**: The demo for the following lab can be seen in the following [link](https://github.com/ataiya/igd/blob/master/demos/Lab01_demo.mov).

Happy Gaming!!! 💯 