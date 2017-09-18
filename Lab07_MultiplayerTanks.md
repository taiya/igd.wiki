# Introduction

In this lab you will use the provided skeleton project in lab07_MultiplayerTanks. Your objective is to add multiplayer capability to tank game from lab05. Specifically, you will implement the client side functionality, and connect your client to a server running in the lab.

## Notes

 - Make sure to set the correct server IP address in the NetworkManager object.

 - To connect to the server, build and launch a WebGL instance of the project.

# Adding Networked Multiplayer to a Game

## Server/Client Model

The network model we will be dealing with in this lab is the client/server model. In this model, there is a single computer (the server) to which all the other computers (the clients) connect. In our case, the clients tell the server about the players' actions, and the server tells the clients about changes in the game state.

## Server Logic

In the AI lab, we used an interface that mimicked human input to allow the computer to control tanks. We can now re-use that interface to allow remote control of tanks across the network. To achieve this, the client sends input data for each frame as a message to the server, which then calls the appropriate functions (`MoveForward()`, `TurnToward()`, etc.) on its local copy of the tank object for that player.

To update the game state of the clients, the server must collect information on all the tanks and bullets in the scene and send it to each client periodically.

The server-side logic for this exercise is already implemented, as it must run on a separate machine. This code is included in the skeleton project for your reference.

## Client Logic

To send a message between client and server, the message information must be stored in an object that can be 'serialized' into a stream of binary data that may be sent over the network. A serializable message class is provided for each message direction: `ClientToServerMessage` and `ServerToClientMessage`. You will need to write code that builds each `ClientToServerMessage` to be sent, and code that handles each incoming `ServerToClientMessage`.

For the outgoing messages, you need to fill in the TODO section in player.cs, setting the correct values for fields in `updateMsg`. You do not need to write any code for handling serialization; this is already implemented for you.

For the incoming messages, you need to fill in the TODO sections in NetworkManager.cs. The incoming messages contain three sections: properties of the enemy tanks, properties of the enemy bullets, and properties of the player tank. You need to update the properties of the local copy of each enemy tank and bullet, as well as the player tank (to make sure the client and server stay in agreement on its location, health, etc.). If you wish to avoid duplicating the tank update code you may fill in and use the `ApplyTo` function in the `TankInfo` class.

Note that directly updating the positions of the tanks will make their motion appear choppy due to network delays. A script called `PositionInterpolater` is provided on each tank object that has a method which may be called to update the position smoothly.

# Preventing Cheating

One advantage of sending only input data to the server is that it makes it more difficult for malicious players to cheat. Even if a player can alter the code of their game client, any attempt to alter the game state will only cause the cheating player to become out of sync with the server, leaving other honest players unaffected. Cheaters can still use knowledge of the game state sent from the server to gain an advantage though. As an example, you could try adding an 'aimbot' script that adjusts your aim to correctly lead moving enemy tanks.