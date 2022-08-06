### Error in Rigging character using Mixamo

*  Export as .fbx file and specify path mode as copy and select the embed textures icon beside it. This will pack all the materials within the fbx file.

      > _The material must only have diffuse and normal maps. other maps like metallic will crash mixamo._

*  Open Mixamo and upload the character.

### Edit animations from Mixamo in unity

* Download the animation without skin and import into unity. Now apply the rig and and root transform changes as required and duplicate just the animation clip. This changes its 'Read-only' property