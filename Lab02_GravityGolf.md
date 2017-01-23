# Downloading the Lab Project

For this lab, you will be working on a pre-built starter material. Please download/clone this repository onto the lab machine and navigate to `lab02_GravityGolf_Start` folder and open it in Unity.

For Clone/Download:
* Method 1: You can press the green button `Clone or Download` and press `Download as Zip` in the dropdown menu on the repository's main page. It will download in the `Downloads` folder in your lab machine. (or)
* Method 2: Go to Terminal in the lab machine -> Navigate to the folder where you want the repo to be downloaded (e.g: `cd Desktop/`) -> Clone the repo ( `git clone https://github.com/ataiya/igd.git`)

# What We Have So Far

Once you have the project open, start the game. The cannon rotates with the A and D keys, while the W and S keys increase and decrease its power. Space Bar fires a meteor, although if you inspect the meteor after firing, you'll notice it doesn't move and instead hides behind the cannon.

It may be worth looking at Cannon.cs, CannonUI.cs, and Meteor.cs if you have extra time during this lab.

# Launching an Object with Velocity

## Adding a Rigidbody 2D

Firstly, we're going to make our meteor move when fired.

However, since we want to create a physics-based game with gravitational forces, we want to move it using a rigidbody. Navigate to the meteor prefab inside the Assets/prefabs folder. Select the prefab, click "add component" in the inspector, and locate the Rigidbody2D component under "Physics 2D > Rigidbody 2D".

**NOTE: Unity uses separate physics engines for 3D and 2D. When using physics-related components, ensure they are 2D components.**

And since our game is in space, we want to change the "Gravity Scale" value to 0, making our meteor float in zero G.

![Rigidbody 2D](https://github.com/ataiya/igd-private/blob/master/assets/rigidbody2Dcomp.png)

## Referencing Our Rigidbody

Calling GetComponent<SomeMonobehavior>() is not all that fast and we want to avoid using it too often. The best way to do that is to store the necessary references to components outside of runtime.

In Meteor.cs, add a new field, `public new Rigidbody2D rigidbody;`. The 'new' simply means we're hiding a deprecated rigidbody field that early versions of Unity used.

Setting up references manually in the inspector can be a pain and subject to error. Alternatively, you can fetch them when loading an object.

Inside the `void Awake()` function, we can add the following line:
```
if (rigidbody == null) rigidbody = GetComponent<Rigidbody2D>();
```
The null check will ensure we won't override the rigidbody if a value has been assigned, but will try to fetch a value if it has not yet been assigned.

## Setting Velocity

Switch over to the Cannon class.

In the update loop, we have the code which fires a meteor:
```
if (canFire)
{
	Meteor shotTemp = Instantiate(shot, transform.position, transform.rotation) as Meteor;
	shotTemp.cannon = this;
	canFire = false;
}
```
Now we need to initialize its velocity. We can access the meteor's rigidbody component, which in turn has a `velocity` field stored as a Vector2. We want to fire the meteor in the direction the cannon is pointed, so we start with the cannon's up vector:
```
shotTemp.rigidbody.velocity = transform.up;
```
Next we want to scale that velocity according to the cannon's power. Lastly the extra 0.1f is just a magic scalar number to make the resulting velocity a more suitable value.
```
shotTemp.rigidbody.velocity = transform.up * power * 0.1f;
```

If you have extra time and wish to learn more about how Unity's rigidbody physics work, [refer to the Unity API on Rigidbody2D](https://docs.unity3d.com/ScriptReference/Rigidbody2D.html)

Playtest your game briefly to make sure your meteor is now launching as intended.

# Creating Gravity

## Creating a Planet Script

Our planet script may be the simplest object class you've written to date. Everything it needs is pasted below.
```
public class Planet : MonoBehaviour
{
    public float mass = 6e24f;
}
```

All we really need from this class is two things:
* an easily adjusted mass value for each planet
* a way to identify a gameobject as being a planet

And this accomplishes those both. The mass 6e24f is a way of writing 6x10^24, which gives sets our default planet mass to a value similar to the earth's mass.

## Letting the Meteor See the Planets

The way we're going to handle this is by storing a List<> of planets in our cannon class. When our cannon spawns a new meteor, it will pass this list on to the meteor.

If this game got more complicated with planets dynamically moving in and out of existance, we may want to think of a different method of approaching this, but for the purposes of this lab, this way is simple.

In Cannon.cs *and* Meteor.cs, add a new public list of all our planets:
```
public List<Planet> allPlanets;
```
*As a side note: ArrayList<> is deprecated. It's recommended to use List<> and include `using System.Collections.Generic;` at the top the file it's used in.*

We'll populate this list in the `void Start()` event function. To do this, Unity provides us with a useful static function call in its base `Object` class: `FindObjectsOfType<>()`
```
void Start()
{
	allPlanets = new List<Planet>(FindObjectsOfType<Planet>());
}
```

Then, back where the firing of our meteor occured, we want to pass the cannon's list on to the newly spawned meteor:
```
shotTemp.allPlanets = allPlanets;
```

With that done, every meteor fired will know about every planet we had in our scene when the cannon's Start() function was called.

## Adding Forces

The last step is relatively straight forward. In Meteor's `void FixedUpdate()` function, below the code which governs its timed expire date, we want to have a loop which iterates through every planet in the scene and adds a force to the meteor which attracts it towards the currently iterated planet. FixedUpdate occurs with a fixed timestep, making it ideal for ensuring that things like physics and AI have consistent behavior.

Using C#'s foreach loop, we can simply do:
```
foreach (Planet p in allPlanets)
{
}
```
And inside that loop is where we'll apply forces to our rigidbody.

To calculate the force that should be added, we first need to get the distance from the meteor to the planet, as a vector. Or:
```
Vector2 pMinusM = p.transform.postion - transform.position;
```
Once we have that vector, we want to increase the meteor's rigidbody.velocity to apply force.

We start with [Newton's Law of Universal Gravitation.](https://en.wikipedia.org/wiki/Newton's_law_of_universal_gravitation#Gravitational_field) A meteor is orders of magnitude smaller than a planet, so we're going to use the gravitational field equation:
```
float distanceKM = pMinusM.magnitude * 20000; //converts the distance from Unity units to Km
float gAcceleration = (6.674e-11f * p.mass) / (distanceKM * distanceKM); //acceleration due to gravity
```

Lastly, since we are using FixedUpdate() rather than Update(), we need to integrate the acceleration by Time.fixedDeltaTime. Earlier we converted from Unity units to Km, so we also need to convert back as well.
```
rigidbody.velocity += (pMinusM.normalized * gAcceleration * Time.fixedDeltaTime) / 20000;
```

Test your code now. Attach the Planet script to the red planet in the center of your scene and try firing a meteor near it. If your results are strange, double check the mass of your planets.

# Trigger Zones

In your scene there should be an game object named "Boundary". If you expand it, you will see it's an empty with 4 child objects: each of which is another game object with a BoxCollider2D on it. These are going to be trigger zones which tell our meteor to destroy itself if it moves outside our game area.

Start by making sure each collider has "Is Trigger" set to true in the inspector. You can select them all to change them all at once.

![Trigger Box](https://github.com/ataiya/igd-private/blob/master/assets/collider2Dtrigger.png)

With that set, we're going to make an OutOfBounds.cs script and attach it to each of our boundary triggers. Similar to Awake(), Update(), Unity has events for when a trigger collider is fired. The event for this is:
```
void OnTriggerEnter2D(Collider2D other)
{
}
```
Where Collder2D other is the collider component of the object which entered the trigger. There is also OnTriggerStay2D (repeats every frame the object is inside) and OnTriggerExit2D (fires the frame an object leaves the trigger).

In our trigger event we simply want to check if the triggering object is a meteor, then call its OnDestroy() function if it is.
```
Meteor meteor = other.gameObject.GetComponent<Meteor>();
if (meteor != null)
{
	meteor.OnDestroy();
}
```
Once you've attached the script to all the boundary pieces, attach it to any planets in the scene and the planet prefab down in your assets. Test the script to make sure the event is firing and the meteor is being destroyed.

That's a quick look at triggers and trigger events. For more information, refer to the Unity documentation.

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

![Build Settings](https://github.com/ataiya/igd-private/blob/master/assets/buildsettings.png)

Remember to make the goal game object's collider a trigger.

With the end of this lab you should be ready to implement most if not all of the core items mentioned in **assignment 1.** Typically, a main menu will exist as one scene while the actual levels of a game will each occupy their own scene.

# Further Notes

[Gaffer on Games: Integration Basics](http://gafferongames.com/game-physics/integration-basics/)
