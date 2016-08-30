The `/Prefabs` folder contains a prefab for the UI, which can be simply dragged and dropped in the scene. The scripts that communicate with the UI to show points or health will do it transparently and will still work if the UI is not present.

![UI](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/User%20Interface%20Example.png)  
*The UI in action for a single-player game*

##Configuration of the game

The UI needs to be setup so that it knows whether to show 1P or 2P UI. 1P UI shows both health and score, while 2P will show score or health depending on the game mode (see below).

![User Interface Inspector](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/User%20Interface.png)  
*The Inspector of the UI prefab*

There can be three game modes:
* **Score** - here you can set a maximum score that will show a "P1 Won the Game" sort of message on screen. If the game is 2P, the UI will show the scores (useful for sport games).
* **Health** - no winning condition, but the game will show a game over screen when the player dies. If the game is 2P, the UI will show the health (useful for competitive, deathmatch shooting games).
* **Endess** - no winning condition, but you can still if the Players have health (through the [HealthSystemAttribute](https://github.com/UnityTechnologies/PlaygroundProject/wiki/Health-System-Attribute) script). The UI will show Scores.

## Resources system

The game supports a resource system / inventory. You can define objects to be resources by attaching the [ResourceAttribute](https://github.com/UnityTechnologies/PlaygroundProject/wiki/Resource-Attribute) script to them, and defining the name of the resource and their value.
When the player touches the Resource, this will be added to the inventory (bottom left corner) and the sprite of the gameObject will be used as an icon.

![Resources](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/Resources%20Example.png)  
*An UI showing two Resources: Keys and Coins*