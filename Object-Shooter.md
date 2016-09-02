The **Object Shooter** allows a gameObject to spawn and shoot other objects.

![Object Shooter](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/Object%20Shooter.png)

Generated objects will always be propelled towards the object's local Y axis. However, you can control the direction of the shooting by creating a sub-object that you rotate in the desired direction.

The Creation Rate parameter is expressed in seconds, and measures the 'fire ratio'. This means that if it's set to 0.5 and you keep the key pressed, an object will be generated every 0.5 second. Think of it as a cooldown.

Don't forget to use a [Timed Self Destruct](https://github.com/UnityTechnologies/PlaygroundProject/wiki/Timed-Self-Destruct) script on the generated objects, otherwise they will never be destroyed and you risk of making the game run slowly on the long run.

##Bullets
The objects generated don't need to be necessarily projectiles, and in fact with this script you can even create a very rudimentary particle system (by generating puffs of smoke, for instance).

However, if you want to shoot bullets for a shooting game, this script will apply a [Bullet Attribute](https://github.com/UnityTechnologies/PlaygroundProject/wiki/Bullet-Attribute) script to the generated objects, and assign them a player ID depending on the object that shot them. This way, when the bullet hits another object that has a [Destroy for Score Attribute](https://github.com/UnityTechnologies/PlaygroundProject/wiki/Destroy-For-Score-Attribute) the game will be able to assign a point to the correct Player.