# Introduction

In this lab you will learn how to create graphical user interface (GUI) elements that you can use to control your games. The starter project contains three scenes with some existing UI elements that you will be adding to. Start by creating a new scene and saving it as `LevelTwo` in the Scenes folder.

# Creating UI Elements

- **Objective** understand how to create and edit UI elements
- In your new scene create a new Panel object from the GameObject->UI menu
- Expand your view to the entire UI canvas by double clicking on the Canvas object in the scene hierarchy
- Add two button objects as children of the panel
- Select the Text object that is created as a child of each button and edit the labels of each button

UI elements make use of the scene hierarchy to help define the positions and sizes of elements relative to each other. Most single elements are actually a hierarchy of objects consisting of boxes, images, and labels.

# UI Element Layout

- **Objective** understand how to lay out user interface elements with RectTransforms
- Select the panel object and switch to the rect transform tool (press T). Set the panel's anchor to the top right of the screen, and resize it to 400x400 units in size
- Move the anchor handles for the first button to the four corners of the panel, and resize it to fit within the top half of the panel.
- Move the anchor handles for the second button to only the bottom corners of the panel, and resize it to fit within the bottom half of the panel.
- Try resizing the panel and see how the buttons react

Anchors make it easy to design interfaces that can scale to different screen sizes automatically. Anchoring to a single point will cause an element to stay stationary relative to that point and fixed in size, while anchoring to a rectangle will cause the element to resize if the rectangle resizes.

# Passing UI Input to Scripts

- **Objective** understand how to use interactive UI elements to control scripts
- Create an object using the wheel sprite in the Sprites folder
- Add a new script to the object with a public void method that moves the object in some direction when the method is called
- Select your first button object and add a call to the `OnClick()` event that calls the method on your new object, then test that pressing the button in game causes the object to move

Input elements communicate with scripts by being attached to specified methods on linked objects. Some elements simply call a method when an event occurs, while others like a slider or text field will also pass a value.

# Changing Scenes

- **Objective** understand how to change the current scene using scripts and/or UI elements
- Add the `SceneChanger` script to the second button and link the `ChangeScene` method in it to the button's `OnClick()` event with the string parameter "MainMenu"
- Run the game and test that pressing the second button loads the MainMenu Scene
- Look at the `SceneChanger` script for an example of how to change scenes from a script
- Look at the `QuitButton` script for an example of how to exit the game from a script

Make sure that you include the line

    using UnityEngine.SceneManagement;

in any script that uses the `SceneManager` class.

Also note that you can not quit from a script while running in the editor. This feature will only work in standalone builds.
