With the **Auto Object Spawner** you can randomly generate new gameObjects in an area one at a time. It can be useful for generating dangerous enemies or, with a very slow spawn rate, power-ups.

![Auto Object Spawner](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/Auto%20Object%20Spawner.png)

This script requires a BoxCollider2D to work, and it will spawn objects inside the collider (set it as trigger to avoid undesired collisions). To adjust the spawn area, use the Collider's Size property.

**Warning:** changing the Collider's Offset property won't affect the spawn area, which will remain centered on the object's pivot.


The spawnInterval property represents the time that goes between one spawned object and the next. This means that if the spawnInterval is 3, objects are going to be spawned at the rate of one every 3 seconds.