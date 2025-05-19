## Export checklist

### Hirarchy

- You have an empty that is named "root" or "Scene Root" and is a Null node (except you only want to export materials, then you can't have a root node)
- Your geometry and nodes are parented to "root" or a child of it (other objects will be ignored on export)
- Your damage nodes (either meshes or emitters) are parented to the correct damage node (like borg structures are parented to root->Damage->Borg)
- Sprite nodes are marked as sprite node
- Emitter nodes are marked as emitter node and have the correct emitter value set
- There are helper functions in the UI to help with parenting multiple objects easily

Best practices:
- All geometry is parented to the "Geometry" node under "root" (except for lods, these need LOD1, LOD2 nodes under the "Geometry" node)
- All sprites are parented to the "Lights" node under "root"
- All hardpoints are parented to the "Hardpoints" node under "root"

### Materials

- All used materials are Armada materials
- All your mesh nodes have an assigned mesh texture
- Unique materials are marked for export correctly

### Animated nodes

- All animated nodes have set first, last fames and a length

## Preparing meshes

Mesh nodes can only have one texture that is used. The update materials button in the UI will apply the loaded texture to all material slots of your mesh. It will also apply the face culling and material type. Loading a new texture will also update all material slots.

### Creating Armada materials

Creating a new armada material is as easy as clicking the Make new material button in the material UI. 
![grafik](https://github.com/user-attachments/assets/cac0a95a-6109-460c-a3e5-34f0ceab72b4)

If the current mesh has no mesh texture set and the material you are converting to an armada material has an image node with an image, it will automatically set the mesh texture in the mesh node. The first found image in the material will be used.
![grafik](https://github.com/user-attachments/assets/e5dffdc4-e48a-4f97-b470-454d40838ba4)

You can rename the armada material from the material UI. You should always apply the name change afterwards with the checkmark button next to it. **Don't change the blender material name manually every after creating an armada material.**

Change the ambient, diffuse and specular color and specular power to your liking. The lighting model will change how the material will look.

```
Lighting model 0: Constant color (only uses the diffuse color)
Lighting model 1: Lambert lighting (uses ambient and diffuse color based on lighting)
Lighting model 2: Phong shading (enables specular lighting on top of lambert lighting)
```

Reusing an existing armada material on another mesh is as easy as selecting a blender material that already uses your armada material and hitting the checkmark button next to the armada material name.

### Mesh shading

When using lighting model 1 or 2, mesh shading becomes important. You can automatically set the shading via shade smooth by angle or shade smooth. Setting hard edges manually in edit mode also works as expected. Some normals shading features of blender aren't supported in the engine of Armada I and II. Like all custom vertex normals are unsupported as the file format doesn't store vertex normals. So, a "Weighted Normal" modifier unfortunately won't do anything in the armada games. Same as setting normals from faces in edit mode.

## Animations

Animations in Armada I and II are limited to translation animations. Armada II can also animate uniform scaling. The exporter will use an average of the scale if the user used non-uniform scales. Make sure your animated node has the correct export settings set. Make sure you parent your nodes to the hierarchy before you start animating them.

![grafik](https://github.com/user-attachments/assets/d642faea-366c-4123-9947-102c248ea23d)

## Exporting

Once everything is prepared, use the export dialog and choose a file name and location. Done

If you want to change the exported sod version, make sure you open the dialog settings and change the game here:

![grafik](https://github.com/user-attachments/assets/d6e43d6b-46c9-45f7-b690-370dc74578bf)


