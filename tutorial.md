**how to import:   **
make a console application  
add the downloaded zip folder to your visual studio project.  
add them as assembly references   

**how to use:   **
go to your program.cs and put `using SauceSharp;` (the main part of the library)   
to open a window and start a game, you need to create an instance of a `Game`. There can only be one. the ctor parameters are self explanatory.   
Now you need some scenes. Each scene is seperate. E.g. you can have a main menu scene and a game scene, they are completely seperate.   
The Game needs a list of scenes. Each scene needs a background colour, and an action that is called when the scene is initiated. By using that action, you can spawn objects on the start of the scene. Alternatively, you can spawn a PhysScene, which inherits from scene, but it has neccessary physics stuff.   
Objects need to be spawned with `Scene.SpawnObject`. They can be destroyed with `Scene.DestroyObject`    
Objects have a drawlayer, which is their order. UI is drawn last, meaning it is on top, and the others are drawn in order. This also doubles as their update function.   
Objects can have components. Components can be added in the ctor, or with an AddComponent call. They can be retrieved with TryGetComponent or GetComponent calls.   
