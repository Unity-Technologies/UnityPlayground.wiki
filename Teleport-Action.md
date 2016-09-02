Use this action to move objects around instantaneously. This could be useful in sports games, when after you score a point you want to restore the position of the players and the ball.

![Teleport Action](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/TeleportAction.png)

You can assign an object to perform the action on by assigning it to the Object to Move property. If you don't do it, the gameObject where the script is applied will be moved.

Additionally, you can use the Stop Movement variable to make sure that after the teleport the object is not moving. If you don't select this checkbox, the object will preserve it's speed and torque.