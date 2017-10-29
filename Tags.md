Tags are used by some scripts to filter objects and decide when to produce their effects. Some scripts filter objects `OnCollisionEnter2D` or `OnTriggerEnter2D`, while others (like HealthSystemAttribute) behave differently depending if the object is tagged as Player or not.

![Tags](https://imgur.com/aZi82UI.png)  
*The Tags selector with the default tags used in this project*

If you import the `ProjectSettings` folder at the start, some extra tags are already defined. Specifically:

* **Player** and **Player2** have to be used on the two players to enable the UI to work properly, damaging of players, scoring points, etc.
* **Enemy**, though not currently used in any script, is useful to define enemies on which to apply the effects of bullets and weapons.
* **Bullet** for projectiles.
* **Ground** used for checking what is ground when the player jumps.

You can filter Tags on [Conditions](https://github.com/UnityTechnologies/PlaygroundProject/wiki/Conditions), and they update automatically to show the whole list of Tags so there's no possibility of making typos.