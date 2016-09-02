The **Jump** script applies a vertical force to the object, to simulate a jump. The push of the jump is applied only once when the key is pressed. For a more continuous force (applied as long as the button is pressed), use [Push with Button](https://github.com/UnityTechnologies/PlaygroundProject/wiki/Push-With-Button)

![Jump](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/Jump.png)

If the Check Ground property is not enabled, the Player is able to jump while in the air. If it is enabled, once the Player jumps the script will check for objects tagged as "Ground". As soon as the Player hits one, he is able to jump again. This is a very simple way of checking if the Player object has its "feet on the ground".