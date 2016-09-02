Use the **Move With Arrows** script to move a character around.

In case of a 2-Player game, you can have one player use the arrow keys and the other the WASD keys.

![Move with Arrows](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/MoveWithArrows.png)

Also, you can **restrict the movement** to only one axis with the Movement Type property. Even though the same effect could be obtained by assigning a constraint on the position of the Rigidbody2D, putting a constraint on this script allows you to be more creative: for instance, you can force the control of the player on the Y axis, while you add a continuous push to the object with the use of an [Auto Move](https://github.com/UnityTechnologies/PlaygroundProject/wiki/Auto-Move) script, to recreate the feel of an horizontal scroll-screen shooter.

Finally, you can make it so the Player gameObject looks at the **direction of movement**. This is perfect for an overhead point of view.

**Warning:** don't forget to tune the Drag property on the character's Rigidbody2D. It is important to eliminate the inertia and make the controls more responsive.