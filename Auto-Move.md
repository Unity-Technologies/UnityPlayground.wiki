**Auto Move** is a script that allows the developer to create an object that has a force continuously pushing it in a direction. Useful for things such as rockets, arrows, and other self propelled objects.

![Auto Move](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/AutoMove.png)  

The direction is expressed through a Vector2 and includes the strength, and it can be absolute or relative to the object's rotation.

**Note:** If you are considering using this script on an prefab created with the help of the [Object Shooter](https://github.com/UnityTechnologies/PlaygroundProject/wiki/Object-Shooter) script, remember that Object Shooter already applies a force to objects when shooting them. In case of a non self-propelled object (like a catapult rock) you don't need Auto Move on the projectile.