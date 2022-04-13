The plugin does not have this functionality built-in, but in the meantime you can use a quirk of Godot to get the line mesh.

1. Copy and paste the `Line3D` or `LinePath3D` node onto itself

![Godot Scene inspector with Context Menu with the Copy option highlighted](https://user-images.githubusercontent.com/29317321/163225053-17207d95-f829-4096-8174-2aaf3ec8a928.png)

![Godot Scene inspector with Context Menu with the Paste option highlighted](https://user-images.githubusercontent.com/29317321/163225251-894ab437-c4a7-4ec3-a88e-a3b558fa8efe.png)

2. Move the new `MeshInstance` out of the node hierarchy

![image](https://user-images.githubusercontent.com/29317321/163225356-0ca5b07c-1948-4347-a6fc-16898b6bdb35.png)

![image](https://user-images.githubusercontent.com/29317321/163225695-97585934-a530-4352-b419-3a0d69d6e194.png)
