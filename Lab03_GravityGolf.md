# Introduction

For this lab, you will be working on a pre-built starter material. Download the repository onto the lab machine. You can press the green button `Clone or Download` and press `Download as Zip` in the dropdown menu on the repository's main page. It will download in the `Downloads` folder of your lab machine. Start Unity and open the GravityGolf folder.
Once you have the project open, start the game. The cannon rotates with the A and D keys, while the W and S keys increase and decrease its power. Space Bar fires a meteor.

# Adding Physics

- **Objective** understand how to enable Unity's physics engine
- add a RigidBody 2D component to the Meteor prefab
- set the *Gravity Scale* to 0

![Rigidbody 2D](https://github.com/ataiya/igd/blob/master/assets/rigidbody2Dcomp.png)

TL;DR As we want to create a physics-based game with gravitational forces, we want to move our meteor using physics. Adding a Rigidbody2D component to a sprite puts it under the control of the physics engine. By itself, this means that the sprite will be affected by gravity and can be controlled from scripts using forces. Unity uses separate physics engines for 3D and 2D. Since our game is in space, we want to change the *Gravity Scale* value to 0, making our meteor float instead of falling down.

# Setting Velocity

- **Objective** understand how to set the velocity property of rigid bodies
- In the Cannon class, add code to fire a meteor
- Set the velocity of the meteor using `getComponent<RigidBody>().velocity`
- Scale the velocity based on the cannon's power
- Play your game to make sure your meteor is launching correctly

TL;DR We need to initialize the velocity of the meteor. We can access the meteor's `RigidBody` component, which has a `velocity` field. We want to fire the meteor in the direction the cannon is pointed, so we use the cannon's up vector `transform.up`. We also want to scale that velocity according to the cannon's power. More information about the physics engine is available in the [Unity's Documentation](https://docs.unity3d.com/ScriptReference/Rigidbody2D.html).

# Applying Forces

- **Objective** understand how to apply forces to a RigidBody
- Use `GameObject.FindGameObjectsWithTag("planet")` to initialize the list of planet instances
- Apply gravitational forces from the planets on the meteor
- Test the game

TL;DR The mass of a planet is orders of magnitude higher than a meteor's. Hence, meteors are attracted to planets by a [gravitational force](https://en.wikipedia.org/wiki/Standard_gravitational_parameter). We want to have a loop which iterates through every planet in the scene and apply a force to the meteor. We will do it in the `FixedUpdate()` method that is called with a fixed timestep, making it ideal for ensuring that things like physics and AI have consistent behavior. We must obtain the list of all the planets that exist in our scene. Each planet has already been applied the "planet" tag, which makes it easy to find them. To calculate the forces, you will need to compute the distance from the meteor to the planet, and use constants to represent the masses of the objects. `RigidBody` components have a `addForce()` method that you may use.

# Scene Loading

There's one last, different trigger we want to implement: our goal area. We want the game to load the next level if the player manages to reach it. In order to do that, we'll make a second script called Goal.cs.

In the fields/properties section of the class, we'll add a string field which will allow you to set what level the goal will load from the editor:
```
public string nextLevel = null;
```

Then we'll set up a trigger function similar to our OutOfBounds script:
```
void OnTriggerEnter2D(Collider2D other)
{
	Meteor meteor = other.gameObject.GetComponent<Meteor>();
	if (meteor != null)
	{
	}
}
```

If our meteor enters the goal, we want to load the next level if there is one. This can be done simply with a single Unity function call inside our earlier `if (meteor != null)` statement:
```
if (nextLevel != null && nextLevel != "")
{
	SceneManager.LoadScene(nextLevel);
}
meteor.OnDestroy(); //so if we don't load a level we keep playing the current one
```

To actually make use of this, you'll need to make a level 2. Make sure you save your level 1 scene now. Then, start adding more planets or moving the goal around to create a new level. Once you're done, go "File > Save Scene As..." and save your scene as level2.unity.

One last important step is to add the new level to Unity's build process, otherwise the SceneManager won't see it. Go "File > Build Settings" and you'll see a window displaying the levels in your build. Click the "Add Open Scenes" button to add level2 to the build.

![Build Settings](https://github.com/ataiya/igd/blob/master/assets/buildsettings.png)

Remember to make the goal game object's collider a trigger.

With the end of this lab you should be ready to implement most if not all of the core items mentioned in **assignment 1.** Typically, a main menu will exist as one scene while the actual levels of a game will each occupy their own scene.