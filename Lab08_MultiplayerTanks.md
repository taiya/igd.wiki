# Introduction

In this lab you will learn about how to add networked multiplayer capability to the tank game from lab06. Specifically, you will implement the client side functionality, and connect your client to a server running in the lab. A starting project is provided.
The network model we will be dealing with in this lab is the client/server model. In this model, there is a single computer (the server) to which all the other computers (the clients) connect. In our case, the clients tell the server about the players' actions, and the server tells the clients about changes in the game state.


# Receive updates from the server

- **Objective** update the local copy of the game state from the server messages
- In `NetworkManager.handleMessageClient()`, use the message object to update the local copy of the game state
- Set the correct IP address in the NetworkManager object (through the Inspector)
- Connect to the server by launching a WebGL instance of the project

To update the game state of the clients, the server must collect information on all the tanks and bullets in the scene and send it to each client periodically. The server-side logic for this exercise is already implemented, as it must run on a separate machine.
To send a message between client and server, the message information must be stored in an object that can be 'serialized' into a stream of binary data that may be sent over the network. A serializable message class is provided for each message direction: `ClientToServerMessage` and `ServerToClientMessage`.
The incoming messages contain three sections: state of the enemy tanks, state of the enemy bullets, and state of the player tank. You need to update the properties of the local copy of each enemy tank and bullet, as well as the player tank (to make sure the client and server stay in agreement on its location, health, etc.). If you wish to avoid duplicating the tank update code you may fill in and use the `ApplyTo` function in the `TankInfo` class.

# Send player's input to the server

- **Objective** understand how to send player's actions to the server
- In `Player.cs`, set the member variables of `updateMsg` to send information about the player's actions
- Test and see if other players correctly receive your player's input

In the AI lab, we used an interface that mimicked human input to allow the computer to control tanks. We can now re-use that interface to allow remote control of tanks across the network. To achieve this, the client sends input data for each frame as a message to the server, which then calls the appropriate functions (`MoveForward()`, `TurnToward()`, etc.) on its local copy of the tank object for that player.

# Position interpolation

- **Objective** learn how to handle a common issue of networked multiplayer games
- In `NetworkManager.handleMessageClient()`, use `PositionInterpolater.SetTargetPosition()` instead of setting the position of the tanks 
- In `PositionInterpolater`, interpolate between the local and server positions of the tanks
- Try the game and adjust the parameters of the interpolation
- Modify `PositionInterpolater` and use some extrapolation to predict players' movements

Directly updating the positions of the tanks will make their motion appear choppy due to the frequency of network updates. A script called `PositionInterpolater` is provided on each tank object that has a method which may be called to update the position smoothly.
Instead of directly setting the position of the tanks to the one given by the server, we can smoothly interpolate towards it, over 10 frames for instance. The same thing could be done for other variables of the game's state. Another thing to try is to extrapolate the positions. Experiment with different parameters. Which solution gives the best results? Why?

# Preventing Cheating

One advantage of sending only input data to the server is that it makes it more difficult for malicious players to cheat. Even if a player can alter the code of their game client, any attempt to alter the game state will only cause the cheating player to become out of sync with the server, leaving other honest players unaffected. Cheaters can still use knowledge of the game state sent from the server to gain an advantage though. As an example, you could try adding an 'aimbot' script that adjusts your aim to correctly lead moving enemy tanks.