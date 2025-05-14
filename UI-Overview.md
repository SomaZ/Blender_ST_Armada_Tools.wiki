## Import operator
![grafik](https://github.com/user-attachments/assets/836d8f15-da44-423a-81a8-38788711d4b4)

## Export operator
![grafik](https://github.com/user-attachments/assets/ac8b7d15-6922-4778-9442-d88f562fb3b3)

## Selected Node panel
In the side panel of your viewport you can find a new tab called "ST:Aramada". If you can't see it, use N on your keyboard or click the tiny left pointing arrow on the right top side of your viewport.

![grafik](https://github.com/user-attachments/assets/2285ef4e-27c1-4f74-9a3e-40eb643d0e22)

Blender meshes are automatically assumed to be mesh nodes. Empties are concidered null nodes as default. You can change their node type via the Make Sprite or Make Emitter buttons. You can animate every node (you shouldn't animate your root node though) in your sod hirarchy, you just have to enable it in the UI.

![grafik](https://github.com/user-attachments/assets/295c96ea-1b60-4f61-b4cd-738ea406eaf2)

### Sprite nodes
Sprite nodes don't have any special properties. The type of sprite is defined via the name of the sprite node in your hirarchy. On export every "." is replaced with an underscore, which means "whitestrobe.01" will be exported as "whitestrobe_01".

### Emitter nodes
Emitter nodes can be named whatever you like in your hirarchy. The type of emitter is defined via the emitter property in the UI

![grafik](https://github.com/user-attachments/assets/6ca475b0-5715-4329-a947-a6636e1b3469)

### Mesh nodes
Mesh nodes have several material settings like the material type, the face culling and the mesh texture. You can also enable texture animations. Once you changed the material type, the culling type or the texture, update the blender materials via the update materials button.

![grafik](https://github.com/user-attachments/assets/0594b3f5-1acc-477e-9196-d2c2f86b59d7)

## Material Export panel
SOD files can share materials. The addon allows for reusing materials and skipping exporting materials via this panel. Having a checkmark in your materials shows that the material will be exported. This can be toggled via the button next to the material.

![grafik](https://github.com/user-attachments/assets/2f24fbd6-326a-42e7-98ab-35913f802e34)

## Helpers panel
This panel is mainly for helping your organizing your sod hirarchy. It can create a default rig, if no proper rig is found. After that, you can select some blender objects and parent them easily to parts of the sod hirarchy.

![grafik](https://github.com/user-attachments/assets/fe878717-e7d4-476d-86c7-854006632092)

## Materials
In your blender materials there's a new panel for managing Armada materials. You can create a new Armada material and tweak it's settings afterwards

![grafik](https://github.com/user-attachments/assets/18731861-c590-4a55-b83b-d707be794dfa)

