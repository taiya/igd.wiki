## Goals

In this lab, you will:
- familiarize yourself with the basic UI of Unity
- learn how to create a project
- learn about GameObjects, how to import assets,

# Creating a New Project

To create a new project in Unity, simply launch the program. At first you should be presented with a list of recent projects. In the top right there will be a NEW button which you should click on now.

Clicking the new button takes you to the project creation screen. Give your project a name and choose a folder you want to create the project in. Before you create your project, make sure that between the two options "3D" and "2D" you have 2D selected. Note that in Unity you create 2D games in the same space that you create 3D games, and selecting one of these two options has no permanent affect on your project—they only determine its initial settings.

Once you have clicked "Create Project", you should be presented with the Unity editor.

# Navigating the Editor

## The Hierarchy window

![The hierarchy window](https://docs.unity3d.com/uploads/Main/Hierarchy.png)

The left-most panel of the editor is called the hierarchy window. It contains a list of every GameObject in the current Scene. You can select them from there. In 2D, the default hierarchy contains only "Main Camera". If you ever lose track of where an object is, select it and press the F key to center your scene view on it.

## The Scene View

![](https://docs.unity3d.com/uploads/Main/SceneViewCallout.png)

In the middle of the screen should be your main 2D scene viewport. You can pan around it using middle mouse button, right mouse button, or alt+left mouse button. You can zoom in and out on your scene by scrolling the middle mouse wheel or by holding alt+right mouse button and dragging. Experiment with these briefly.

In the top left of our middle view are two important tabs: the "Scene" and the "Game" tabs. If you click the Game tab you will be presented with a blank blue screen. This is what your game looks like at the moment and what your main camera is seeing. The main camera you saw earlier in the scene view: it's the white box with a camera icon in the middle. Left click on it now.

In the bottom right of the scene view you'll see a preview window with the blue screen we saw earlier.

## The Inspector window

![](https://docs.unity3d.com/uploads/Main/InspectorWindowCallout.png)

To the right is the inspector window. It lists all the components associated with the currently selected object. You can see the camera currently has 5 components. The inspector is where you'll be adjusting the values and parameters of objects within your scene.

If you moved the camera object around at all earlier, make sure you set the value of Transform > Position back to (0,0,-10). You can also move objects using the editor gizmos, which you can bring up by selecting an object and pressing W (for position), E (for rotation), or R (for scaling).

## Project/Console window

![](https://docs.unity3d.com/uploads/Main/ProjectWindowCallout.png)

Lastly, below our scene/game viewport is the project's Assets folder view and the debug console. At the moment both are empty, but we'll use them later.

# Adding an Object to the Scene

At the top of Unity, click GameObject > 2D Object > Sprite to create a new sprite object in our current scene. If you look at the scene hierachy, you'll see our new object has been created, and selecting it shows its components. Rename the newly created object to "Tank".

Currently our sprite has no visual component, and so the sprite object isn't visible in our scene view. In the Inspector, if you look at Sprite Renderer > Sprite in ourly newly created object's components, you'll see that the field has a value "None (Sprite)"

To give our desired appearance, we have to import an image for it to use.

## Importing a Sprite to Unity

To import a sprite to Unity, you have to import it into your project's Assets folder. You can do this by right-clicking on the Assets window, selecting "Import New Asset..." and finally selecting the image you want to import. For this lab, download and use the image below:

![Tank Sprite](https://github.com/ataiya/igd/blob/master/assets/Tank.png)

After importing the sprite, click on it in the Unity editor in the project assets folder view. You'll see to the right that the inspector shows its import settings. Right now the texture type should be "Sprite (2D and UI)" and we shouldn't have to change anything. Just something important to note for future use.

Now that the sprite is imported, select your sprite object "Tank" using the hierarchy. Drag and drop the image from the Assets window over to the box where it says "None (Sprite)". Doing this will assign the field's value to the drag-and-dropped image.

# Saving the Scene

Now that we've changed our scene, we should save. Click File > Save and name your scene "main". Unity allows you to save multiple scenes and name them whatever you want. In simple cases, a Unity game will have one scene per game level. Today's lab only requires our current scene, so simply save that for now.

Once the scene is saved, you should be able to find it in the project file viewer. Press Ctrl+S or use File > Save Scene to save it again when you make future changes.

# Writing a Script

Now that we have our sprite, we want to program it. Right click a blank space in the project file viewer and go Create > C# Script. Name the script "TankMovement" and hit enter to finalize it. Now that it's created, double click it to open visual studio (or MonoDevelop in Mac).

Once visual studio (or MonoDevelop in Mac) finishes opening for the first time, you'll be presented with Unity's basic script template.

There's three things to note here:
- The TankMovement class you have created is inheriting from a class called MonoBehaviour
- There is a Start() function
- There is an Update() function

MonoBehaviour is the base class of every GameObject component Unity has. It's a base class of the Camera component your camera had and a base class of the Sprite Renderer component where we dragged-and-dropped our images earlier. To create a component which can be attached to a GameObject, you need to inherit from this class.

Start() and Update() are both events that MonoBehaviour classes have access to. Start() will run the code inside its function at the game's start. Update() will run the code inside its function once every single frame. (Optional: For an exhaustive list of every event and its execution order, see [this Unity manual page.](https://docs.unity3d.com/Manual/ExecutionOrder.html))

## Adding Movement

We want our tank to move forward and backward, and to be able to turn left and right.

Start by decalaring 3 public fields inside our new TankMovement class:

```
public float forwardMovement;
public float backwardMovement;
public float turnRate;
```

For now we don't need to give them any value, but we'll get to that in a little bit.

Inside the Update() function we want to only execute certain actions when the keys are being held down. The simple way to do this in Unity is using the Input class like so:

```
void Update() {
	if (Input.GetKey(KeyCode.W))
	{

	}
	if (Input.GetKey(KeyCode.S))
	{

	}
	//and the same for A and D
}
```

Now the code we place inside these blocks will execute during the frames where we're holding down the relevant input.

In Unity, every MonoBehaviour component will have references to many other classes and access to a slew of functions. To make our tank go forward, we're going to use the gameObject field, which will contain a reference to the GameObject our component becomes attached to.

Every GameObject is guaranteed to have a Transform component which dictates its position/rotation/scale in the scene. So we'll implement movement inside our W input block like so:

```
gameObject.transform.position += gameObject.transform.up * forwardMovement;
```

This will make our gameobject's position update every frame along the gameObject's local "up" vector, multiplied by our forwardMovement speed value.

However, something is still missing. What if our game ran at 60 frames per second or 120? At 120 fps, our update code would execute twice as much and the object would move twice as far in the same amount of time. To decouple our movement code from the game's frame-rate, we have to multiply our value by a deltaTime: the amount of time that passes between frames.

```
gameObject.transform.position += gameObject.transform.up * forwardMovement * Time.deltaTime;
```

Time.deltaTime is a public static variable Unity provides you with, so you can access from anywhere. You'll likely make heavy use of it, so it's worth remembering.

transform.up is a unit vector of length 1, Time.deltaTime is the amount of seconds which have passed since last frame (as a floating-point decimal), so that means our tank will move at forwardMovement units per second. Just something to keep in mind for when we finally give it a value.

Repeat this process for downward movement, using the backwardMovement field we declared earlier.

Now that our tank can (theoretically) move forward and backward, let's move on to turning—or more accurately: rotation.

The Transform component we just used also has a Rotate() method. We'll be using it by passing it 3 floats: an x, y, and z rotation. These are called [Euler angles.](https://en.wikipedia.org/wiki/Euler_angles) The rotation we want to use is the z one. In order to turn turnRate degrees per second, we pass the Rotate() function the following:

```
transform.Rotate(0f, 0f, turnRate * Time.deltaTime);
```

To turn the other direction we do the same, but make the z value passed in negative.

One last important thing before we return to the editor is learning how to log things in the console! To do so, type the following code into our start function:

```
Debug.Log("Ready to roll out!");
```

This will log a string in the console when this code executes.

## Assigning Fields via the Inspector

Once we're done writing our script, we can save it and return to the Unity editor.

Select our tank sprite game object, and click-and-drag our TankMovement script onto the empty space in our game object's inspector view, next to where it says "Add Component". (Optional: alternatively you can click "Add Component" and either type in your script's name or click: Scripts > TankMovement)

Once our script is added you will see that it has some fields which we can set! This is a super easy way of using the same script on lots of objects but giving them different parameters. By changing the values of forwardMovement, backwardMovement, and turnRate on this object, you are ONLY changing them for this one object.

With our movement script written, let's move on to the dramatic finale...

# Playing the Game

Click the big play button up at the top.

The pause button (as you may have guessed) pauses the game.

Hitting play a second time ends the game.

You can switch to scene view while the game is playing. This can be extremely useful when the camera's viewpoint just isn't good enough, or if you want to select something to change its parameters mid-play.

If you go to the console view, you should see it debug logged our debug log statement.

DO NOTE that any changes made while a game is in play mode will be lost and reverted once play mode ends. Remember to stop the game before making changes to your scene.

The final output of this lab session can be viewed in the following [demo video](https://github.com/ataiya/igd/blob/master/demos/Lab01_demo.mov).

Repeat this process to add the second sprite below which will serve as our background. (Optional: you may want to rename your scene objects using the inspector.)

# Extra

IF you complete this lab with time to spare, try figuring out how to use the below sprite as a tiled background for your tank.

![Background Sprite](https://github.com/ataiya/igd/blob/master/assets/Dirt.png)

# Further Material
- [Transform class API](https://docs.unity3d.com/ScriptReference/Transform.html)
- [Unity's official learning portal](https://unity3d.com/learn)
- [Unity interface overview](https://youtu.be/D7v2pjke5sc)

# Saving the project into your workspace
In order to save your projects in your personal network mounted hdrive in OSX so that you can access them from any machine in the lab please follow the steps given below.
* Open Terminal - `Cmd + Space` -> This will open `Spotlight Search` -> Type `Terminal` and press `return`.
* Navigate to your workspace - Type `cd` and press `return` to ensure that you are in the `~/` directory -> Type `cd ../../Volumes/<your-username>/` and press `return` to enter into your workspace.
* Let your project directory's name be `<project-name>` and assume your project is on `Desktop`, type in the following command to move the whole project directory into your workspace - `mv ~/Desktop/<project-name>/ ./`
* Once your project is moved into your workspace you can check that project is moved properly by typing `ls` in the terminal. This will give you the list of all the contents in your directory (or) workspace.
