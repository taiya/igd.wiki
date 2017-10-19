# Introduction

![](https://github.com/ataiya/igd/blob/master/assets/lab06_screenshot.png?raw=true)

The objective of this lab is to learn how to use particle systems and sound effects. The provided scene has a fighter jet which can be controlled using the WASD keys which will respawn upon being crashed into the ground. Pressing the Space key shoots fireworks.

# Particle Systems

- **Objective** learn how to use particle systems in Unity
- Add a `ParticleSystem` component to each engine to simulate the  exhaust and tweak their parameters
- Add a `ParticleSystem` to the DeathExplosion prefab to simulate the explosion of the plane
- Add secondary explosions to the fireworks by adding a sub-emitter to `FireworksExplosion`

Particle systems are useful in situations where many simple objects need to be simulated and drawn to create a visual effect. Particle systems allow an entire population of particles to be treated as a single object which greatly reduces overhead compared to frequently creating, drawing, and destroying many full game objects.
Please refer to [Unity's documentation](https://docs.unity3d.com/Manual/PartSysUsage.html) for more details.

# Sound Effects

- **Objective** learn how to use sound effects in Unity
- Add an `AudioListener` component to the main camera
- Add `AudioSource` components to the engines and have them loop the provided engine sound
- Add an `AudioSource` to the `DeathExplosion` prefab set to play an explosion sound once when it is instantiated (_Play on Awake_)
- Add an `AudioSource` of the `firework` sound to the `FireworksMissile` object
- Modify `Fireworks.cs` to play it when the spacebar is pressed using `AudioSource.Play()`
- Modify `Fireworks.cs` to instanciate and play an explosion sound at each firework explosion

3D sound requires two kinds of object to work: AudioSources and an AudioListener. Keeping track of the locations of the sources and listener allows the audio to be spatialized. AudioSources can work in two ways: they can be set to play their audio clips automatically with the option to loop, or they can be triggered from a script using AudioSource.Play(). Make sure to set the 'Spatial Blend' to full 3D for any audio sources you add.
