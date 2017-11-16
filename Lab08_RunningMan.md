![](https://github.com/ataiya/igd/blob/master/assets/ethan.png?raw=true)


# Introduction

The objective of this lab is to add a simple animated controllable character to the scene, using both the built-in Unity skinned meshes and a custom implementation.

# Importing a Rigged Model

- **Objective** learn how to import a skinnned character
- In `Standard Assets/Characters/ThirdPersonCharacter/Models/`, drag-n-drop _Ethan_ in the hierarchy
- Select a limb in the hierarchy and try rotating it in the scene view
- Notice how this deforms the mesh

A rigged model can be imported like any other, simply find the model in the assets view and drag it into the scene. Look at the hierarchy of the resulting object. You should see a 'skeleton' hierarchy of empty objects.

# Animation Controllers

- **Objective** understand how characters can be controlled
- Open `CharacterController` and take note of how the states and parameters are set up
- Drag the controller into the corresponding slot of Ethan's `Animator` component
- Add the `CharacterControl` script to Ethan to control him with WASD
- (_optional_) attach the camera to the character by making `CameraTarget` a child of `Ethan`
- Try it

To actually animate our mesh we need an Animation Controller, which is a type of asset that describes a state machine where each state corresponds to an animation. The animation controller can be assigned a number of parameters that control the transitions between states.

# Linear Blend Skinning

- **Objective** understand how to implement _Linear Blending Skinning_
- Drag the `CustomCharacter` prefab into the hierarchy
- Implement _Linear Blending Skinning_ in `CustomLBSkin`

The body mesh we use in this lab is a single mesh object, but we need it to deform to match the movements of the animated skeleton. To do this we use a method called vertex _skinning_, in which each vertex is assigned a subset of bones in the skeleton, each with a corresponding weight. The weights are used to calculate the actual displacement of the vertex as a weighted sum of the displacements calculated using each bone's transformation.

Unity handles these calculations automatically, but it is useful to implement them yourself to see how they work. You are provided with a `CustomCharacter` prefab which has the scripts and components set up to do this.

For this part you will need to fill in the TODO sections in CustomLBSkin.cs.

The first step is to calculate the 'inverse bind pose' matrices for each bone. These matrices represent the transformation from the local space of the mesh to the local space of each bone, and need only be calculated once as they do not change. The following expression can be used for this calculation:

    bones[i].worldToLocalMatrix * transform.localToWorldMatrix

Matrix multiplications can be read backwards to see the chain of transformations being applied. This shows us that the above calculation represents the following chain:

 > Mesh Local Space -> World Space -> Bone Local Space

Next you need to calculate the bone matrix which applies a bone's transformation to a vertex. Because the bones are animated, their transformations change each frame and this matrix must be updated. The following expression can be used for this calculation:

    transform.worldToLocalMatrix * bones [i].localToWorldMatrix * inverseBindPoses [i]

The transformation chain corresponding to this calculation is:

 > Mesh Local Space -> World Space -> Bone Local Space -> World Space -> Mesh Local Space

It may look like this does nothing, but keep in mind that each bone's transformation changes every frame, and the inverse bind pose matrix does not.

Finally, we need to apply these transformations to the mesh vertices and normals. In Unity, each vertex can be associated with a maximum of four bones. The provided `weights` array contains the four bone index and weight values for each vertex. To calculate the contribution to a vertex position from its first bone the following expression can be used:

    weights [i].weight0 * boneMatrices [weights [i].boneIndex0].MultiplyPoint (baseVerts [i])

The calculation for the normals is the same, only the `MultiplyVector` function is used instead, which handles the math for treating the vector as a direction instead of a position. For example:

    weights [i].weight0 * boneMatrices [weights [i].boneIndex0].MultiplyVector (baseNormals [i])