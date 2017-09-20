![The final output of this lab session ](https://github.com/ataiya/igd/blob/master/assets/lab1.gif?raw=true)

## Goals

In this lab, you will:
- familiarize yourself with the basic UI of Unity
- learn how to create a Unity project
- learn about GameObjects, Components, Sprites
- implement your first C# script to animate an object

## Creating a New Project

To create a new project in Unity, simply launch the program. At first you should be presented with a list of recent projects. In the top right there will be a NEW button which you should click on now.

Clicking the new button takes you to the project creation screen. Give your project a name and choose a folder you want to create the project in. Before you create your project, make sure that between the two options "3D" and "2D" you have 2D selected. Note that in Unity you create 2D games in the same space that you create 3D games, and selecting one of these two options has no permanent affect on your project—they only determine its initial settings.

Once you have clicked "Create Project", you should be presented with the Unity editor.

## Unity's User Interface

A video presentation of Unity's interface is available here: [https://youtu.be/D7v2pjke5sc](https://youtu.be/D7v2pjke5sc)

### The Hierarchy window

![The hierarchy window](https://docs.unity3d.com/uploads/Main/Hierarchy.png)

The left-most panel of the editor is called the hierarchy window. It contains a list of every GameObject in the current Scene. You can select them from there. In 2D, the default hierarchy contains only "Main Camera". If you ever lose track of where an object is, select it and press the F key to center your scene view on it.

### The Scene View

![](https://docs.unity3d.com/uploads/Main/SceneViewCallout.png)

In the middle of the screen should be your main 2D scene viewport. You can pan around it using middle mouse button, right mouse button, or alt+left mouse button. You can zoom in and out on your scene by scrolling the middle mouse wheel or by holding alt+right mouse button and dragging. Experiment with these briefly.

In the top left of our middle view are two important tabs: the "Scene" and the "Game" tabs. If you click the Game tab you will be presented with a blank blue screen. This is what your game looks like at the moment and what your main camera is seeing. The main camera you saw earlier in the scene view: it's the white box with a camera icon in the middle. Left click on it now. In the bottom right of the scene view you'll see a preview window with the blue screen we saw earlier.

### The Inspector window

![](https://docs.unity3d.com/uploads/Main/InspectorWindowCallout.png)

To the right is the inspector window. It lists all the components associated with the currently selected object. You can see the camera currently has 5 components. The inspector is where you'll be adjusting the values and parameters of objects within your scene.

If you moved the camera object around at all earlier, make sure you set the value of Transform > Position back to (0,0,-10). You can also move objects using the editor gizmos, which you can bring up by selecting an object and pressing W (for position), E (for rotation), or R (for scaling). You can also access these with the buttons above Hierarchy.

### Project window (Assets)

![](https://docs.unity3d.com/uploads/Main/ProjectWindowCallout.png)

Below the scene/game viewport is the project's Assets window. This is where the assets you have imported into your project are listed. It reflects the content of the Assets folder inside your project's folder. You can open the project's folder by right-clicking on the Assets window and selecting "Show in Explorer" (or "Reveal in Finder").

## Adding an Object to the Scene

At the top of Unity, click GameObject > 2D Object > Sprite to create a new sprite object in our current scene. If you look at the scene hierachy, you'll see our new object has been created, and selecting it shows its components. Rename the newly created object to "Tank".

Currently our sprite has no visual component, and so the sprite object isn't visible in our scene view. In the Inspector, if you look at Sprite Renderer > Sprite in ourly newly created object's components, you'll see that the field has a value "None (Sprite)"

To give our desired appearance, we have to import an image for it to use.

## Importing a Sprite to Unity

To import a sprite to Unity, you have to import it into your project's Assets folder. You can do this by right-clicking on the Assets window, selecting "Import New Asset..." and finally selecting the image you want to import. You can also do it by saving your image directly into in Asset folder of the project. For this lab, download and use [Tank.png](https://github.com/ataiya/igd/blob/master/assets/Tank.png?raw=true) (found in igd/assets/).

After importing the sprite, click on it in the Unity editor in the project assets folder view. You'll see to the right that the inspector shows its import settings. Right now the texture type should be "Sprite (2D and UI)" and we shouldn't have to change anything. Just something important to note for future use.

Now that the sprite is imported, select your sprite object "Tank" using the hierarchy. Drag and drop the image from the Assets window over to the box where it says "None (Sprite)". Doing this will assign the field's value to the drag-and-dropped image. An faster way to do this is to directly drag-n-drop a sprite from the Asset window to the Scene or Hierarchy window.

## Saving the Scene

Now that we've changed our scene, we should save. Click File > Save and name your scene "main". Unity allows you to save multiple scenes and name them whatever you want. In simple cases, a Unity game will have one scene per game level. Today's lab only requires our current scene, so simply save that for now. Once the scene is saved, you should be able to find it in the Assets viewer.

## Playing the game

You can test the game by clicking on the Play button above the Scene window. You should see your tank on a blue background. Note that any changes made while a game is in play mode will be lost and reverted once play mode ends. Remember to stop the game before making changes to your scene.

If the tank is takes too much space, you can resize it by selecting it and adjusting its scale in the Inspector, or changing the size of the camera.

## Writing a Script

Because we want to drive our tank on the battlefield, we need to add a script to control it with the keyboard.
Right click in the Assets window and do Create > C# Script. Name the script "TankMovement". Now that it's created, double click it to open visual studio (or MonoDevelop in Mac).

Once your IDE opens, you'll be presented with Unity's basic script template.

There's three things to note here:
- The TankMovement class you have created is inheriting from a class called MonoBehaviour
- There is a Start() function
- There is an Update() function

MonoBehaviour is the base class of every GameObject component Unity has. It's a base class of the Camera component your camera had and a base class of the Sprite Renderer component where we dragged-and-dropped our images earlier. To create a component which can be attached to a GameObject, you need to inherit from this class.

Start() and Update() are both events that MonoBehaviour classes have access to. Start() will run the code inside its function at the game's start. Update() will run the code inside its function once every single frame. (Optional: For an exhaustive list of every event and its execution order, see [this Unity manual page.](https://docs.unity3d.com/Manual/ExecutionOrder.html))


## Console window

The Console Window shows errors, warnings and other messages generated by Unity. To aid with debugging, you can also print your own messages. To do so, put the following code into our start function:

```
void Start () {
	Debug.Log("Ready to roll out!");
}
```

This will print a string in the console when the object is initialized. If you start the game, you should see it in the console window.

![](https://github.com/ataiya/igd/blob/master/assets/console.PNG?raw=true)

## Adding Movement

We want our tank to move forward and backward, and to be able to turn left and right. Replace the Update() function with this code:

```
void Update() {
	if (Input.GetKey(KeyCode.W))
	{
		gameObject.transform.position += gameObject.transform.up * 0.01f;
	}
}
```

Input.GetKey() allows you to check if a key is being pressed down. In Unity, every MonoBehaviour component will have references to many other classes and access to a slew of functions. To make our tank go forward, we use the gameObject field, which will contain a reference to the GameObject our script component will be attached to. Every GameObject has a Transform component which dictates its position/rotation/scale in the scene. This will make our gameobject's position update every frame along the gameObject's local "up" vector, multiplied by a constant.

Back in Unity, select the tank object, attach the script to it by drag-and-dropping it in the Inspector window.
Start the game. The tank should now move by pressing W.

## Turning

Now that you have understood how to move an object forward, you can easily do the same thing by adding similar code for going backward (S key). In order to rotate the tank (with A and D), use this code:

```
gameObject.transform.Rotate(0f, 0f, 1.0f);
```

The Transform component we just used also has a Rotate() method. We'll be using it by passing it 3 floats: an x, y, and z rotation. These are called [Euler angles](https://en.wikipedia.org/wiki/Euler_angles). The rotation we want to use is the z one.

Try your game. The tank is now able to move anywhere! But maybe it is going too slow? Or too fast?

## Setting object fields via the Inspector

In order to adjust the speed of our tank, we could tune the constants that we use in our code but there is a more convenient way to do it than to go back and forth between Unity and the IDE.

Start by declaring 3 public fields inside our new TankMovement class:

```
public class TankMovement : MonoBehaviour {

	public float forwardMovement;
	public float backwardMovement;
	public float turnRate;

	...
}
```

These variables are accessible directly from the Unity UI! In the Inspector, go to your script component and you should see it. This is a super easy way of using the same script on lots of objects but giving them different parameters. By changing the values of forwardMovement, backwardMovement, and turnRate on this object, you are ONLY changing them for this one object. Now let's replace our constants with these variables in our code.

```
gameObject.transform.position += gameObject.transform.up * forwardMovement; // Same thing for the other actions
```

You can now easily tune the speed of our tank directly in the Unity window. But don't forget that values that are set while playing are only temporary.

## Frame rate independence

However, something is still missing. What if your values are tuned while your game runs at 60 frames per second and your friend plays it with a super computer that will run at 120 fps? At 120 fps, our update code would execute twice as often and the object would move twice as fast. To decouple our movement code from the game's frame-rate, we have to multiply our value by a deltaTime: the amount of time that passes between frames.

```
gameObject.transform.position += gameObject.transform.up * forwardMovement * Time.deltaTime;
```

Time.deltaTime is a public static variable Unity provides you with, so you can access from anywhere. You'll likely make heavy use of it, so it's worth remembering.
transform.up is a unit vector of length 1, Time.deltaTime is the amount of seconds which have passed since last frame (as a floating-point decimal), so that means our tank will move at forwardMovement units per second. You will probably have to tune your tank speed again.

## Extra

Tanks are more efficient on the ground. If you complete this lab with time to spare, try figuring out how to use the below sprite as a tiled background for your game.

![Background Sprite](https://github.com/ataiya/igd/blob/master/assets/Dirt.png)

## Further Material
- [Transform class API](https://docs.unity3d.com/ScriptReference/Transform.html)
- [Unity's official learning portal](https://unity3d.com/learn)
- [Unity interface overview](https://youtu.be/D7v2pjke5sc)

## Saving the project into your workspace
In order to save your projects in your personal network mounted hdrive in OSX so that you can access them from any machine in the lab please follow the steps given below.
* Open Terminal - `Cmd + Space` -> This will open `Spotlight Search` -> Type `Terminal` and press `return`.
* Navigate to your workspace - Type `cd` and press `return` to ensure that you are in the `~/` directory -> Type `cd ../../Volumes/<your-username>/` and press `return` to enter into your workspace.
* Let your project directory's name be `<project-name>` and assume your project is on `Desktop`, type in the following command to move the whole project directory into your workspace - `mv ~/Desktop/<project-name>/ ./`
* Once your project is moved into your workspace you can check that project is moved properly by typing `ls` in the terminal. This will give you the list of all the contents in your directory (or) workspace.
