### NOT SWITCHING FROM CHASE TO ATTACK STATE

The enemy(wolf) after being in the attack state, chases the player if the player is out of the attacking range and in the chasing range. Then even though the player gets back to the attacking range, the enemy keeps running on the spot(still in the chase state) without switching to the attack state.


Fix: the problem was with the stopping distance of the navmesh agent. A stopping distance value of less than 1 proved to be working. 

### UNPACKING WITHOUT BREAKING 

When you unpack a prefab, you lose its connection to the model and therefore you won't be able to make any mesh changes. The solution is to make a prefab variant rather than unpacking the prefab. Hence the project should now contain two assets. One is the original model blend/fbx file and another is a prefab variant file. This is the preferred way of working.

Naming convention
original/root model: SM_modelName
prefab variant: PFB_modelName

Note that the root and variant must have the same name, for easy identification of the root of the prefab variant. 

### LIGHT PROBES IN MULTISCENE LOADING

Problem: Light probes from one scene are carried on to the next. Light probes are not updated in the multi-scene view.

Reason: When you load a Scene with LoadSceneMode.Additive, or unload a Scene with UnloadSceneAsync, Unity does not update the tetrahedral tessellation.

Fix: To force Unity to update the tetrahedral tessellation, you can call LightmapSettings.lightProbes.Tetrahedralize()
Suppose u open a scene called S2, u need to have all the lights and light probes of S1, S2 and S3 in S2(in the exact position). This can help perform a seamless transition of light probes when loading and unloading scenes. Note that the ambient lighting needs to be the same for all scenes 


