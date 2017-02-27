# Introduction

![](https://github.com/ataiya/igd/blob/master/assets/lab05_screenshot.png?raw=true)

In this lab you will use the provided skeleton project in lab05_FighterJetFX. The objective of this lab is to add particle and sound effects to an existing project. The provided scene has a fighter jet which can be controlled using the WASD keys which will respawn upon being crashed into the ground.

Your task is to add the following effects:

 - Glowing exhaust and jet noises from the jet engines

 - An explosion when the plane hits the ground

 - Fireworks launched from the plane that light up their surroundings

# Particle Systems

Particle systems are useful in situations where many simple objects need to be simulated and drawn to create a visual effect. Particle systems allow an entire population of particles to be treated as a single object which greatly reduces overhead compared to frequently creating, drawing, and destroying many full game objects.

## Particle Emitters

Particles are emitted by objects with ParticleSystem components, each of which can emit one kind of particle. The inspector interface for this component consists of a list of modules that can be enabled or disabled. Each module can be expanded to show the settings specific to that module.

### Emission Rate

The 'Emission' module contains settings for how particles are created. There are two ways that a particle can be emitted: normal emission, which produces one particle at a time at a rate specified by 'Rate over Time', and Bursts, which create many particles at once at a specific time. You can add or remove bursts with the plus and minus controls in the emission module.

### Emitter Shape

The 'Shape' module controls where particles are created relative to the emitter position and what direction their initial velocity has. For example, a zero-radius sphere will spawn all particles at a single point with completely random directions. A cone spawn particles at its point with the particle directions limited to its angle.

### Sub Emitters

Particles can be configured to act as emitters themselves using the 'Sub Emitters' module. This module allows you to pick another particle emitter object and choose an event (Birth, Death, or Collision) to trigger it on. Any time one of these events occurs for a particle, the sub-emitter will be activated and will emit its particles from the location of the parent particle.

## Particle Properties

![](https://github.com/ataiya/igd/blob/master/assets/particle_system.png?raw=true)

### Basic Properties

 - The amount of time in seconds that the emitter will run for after being started is 'Duration'.

 - 'Looping' controls whether or not the emitter needs to be manually restarted from code after finishing.

 - The starting velocity of an emitter's particles are set with the 'Start Speed' value.

 - The time that a particle is displayed before being destroyed is 'Start Lifetime'.

 - The maximum number of particles allowed at one time for a single emitter is 'Max Particles'.

 - The 'Simulation Space' determines what object the particle positions are relative to. If set to local, they will follow the movement of the emitter even after they are emitted.

### Color and Material

The color of each particle is controlled by the 'Start Color' setting, or the 'Color over Lifetime' module if it is enabled. This module allows you to set a gradient which will determine the color of each particle between the time it is emitted and the time it is destroyed.

The particle texture and blending mode is determined by the material set in the 'Renderer' module. Using an additive shader will only add the value of the texture to the underlying pixel, meaning that dark colors in the texture will not be visible. An alpha blended material will mix the background value with the texture value according to the texture's alpha channel. An additive material asset with a simple dot texture is provided.

### Trails

In addition to drawing an image at the current location of the particle every frame, we can draw a trail along the path that the particle has followed using the 'Trails' module. If you enable this, be sure to add a trail material such as the provided 'AdditiveTrail' material to the 'Renderer' module.

### Texture Animation

If you want the texture of a particle to change over time, enable the 'Texture Sheet Animation' module. This displays a different subsection of the particle texture at different points throughout the particle's lifetime. You can use the provided 'Exhaust' material for this which has a 4x1 Tiles layout.

### Lights

We often want to use particles to represent objects that are emitting light. The 'Lights' module allows us to attach dynamic lights to particles so that they cast light onto the objects around them. Dynamic lights are computationally expensive, so only a fraction of particles defined by the value 'Ratio' will receive a light. The parameters of each light are specified by a prefab light object. For the fireworks particles you can use the provided FireworksLight prefab.

### Collision

To make particles interact with solid objects, you can enable the 'Collision' module. You can choose to use general collision detection or limit it to specific planes. For this exercise, you should have the fireworks particles collide with a plane specified by the transform of the Ground object.

### Noise

If you want particles to have some randomness to their motion, you can enable the 'Noise' module and experiment with the Strength and Frequency options. You can use this to make the motion of the fireworks particles more natural (as if they are moving through turbulent air).

## Hints

 - For the fireworks, you will need the three particle emitters that are children of FighterJet: FireworksMissile, FireworksExplosion, and FireworksSubExplosion. Pressing space triggers the first, which triggers the second, which triggers the third.

 - For the engine exhaust, use the engine gameobjects under FighterJet that are already aligned with the mesh.

 - For the plane explosion, use the particle system on the DeathExplosion prefab, which will be instantiated any time the plane hits the ground.

# Sound Effects

![](https://github.com/ataiya/igd-private/blob/master/assets/audio_source.png?raw=true)

3D sound requires two kinds of object to work: AudioSources and an AudioListener. Keeping track of the locations of the sources and listener allows the audio to be spatialized. AudioSources can work in two ways: they can be set to play their audio clips automatically with the option to loop, or they can be triggered from a script using AudioSource.Play().

## Hints

 - Add an AudioListener to the main camera, as this will be the location of the player's "ears" in the game world.

 - To add the engine sounds, simply add AudioSources to each engine and have them loop the provided jet engine sound.

 - To add the plane crash explosion sound, add an audio source to the DeathExplosion prefab set to play an explosion sound once when it is instantiated (Play on Awake).

 - For the fireworks launch sound, add an audio source to the FireworksMissile object, and fill in the TODO in Fireworks.cs to play it when the spacebar is pressed.

 - The fireworks script is set up to instantiate an AudioSource prefab when each fireworks explosion occurs. Use this to have an explosion sound play for each of these events.

Note: make sure to set the 'Spatial Blend' to full 3D for any audio sources you add.