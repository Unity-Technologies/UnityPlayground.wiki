The `/Prefabs` folder contains a prefab for the UI, which can be simply dragged and dropped in the scene. The scripts that communicate with the UI to show points or health will do it transparently and will still work if the UI is not present.

The UI needs to be setup so that it knows whether to show 1P or 2P UI. 1P UI shows both health and score, while 2P will show score or health depending on the game mode (see below).

There can be three game modes:
* Score - here you can set a maximum score that will show a "P1 Won the Game" sort of message on screen. If the game is 2P, the UI will show the scores (useful for sport games).
* Health - no winning condition, but the game will show a game over screen when the player dies. If the game is 2P, the UI will show the health (useful for competitive, deathmatch shooting games).
* Endess - no winning condition, but you can still if the Players have health (through the [HealthSystemAttribute](https://github.com/UnityTechnologies/PlaygroundProject/wiki/Health-System-Attribute) script). The UI will show Scores.