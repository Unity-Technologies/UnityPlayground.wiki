This action is used to consume Resources that the player might have acquired.

If the Player has enough of the specific Resource, the Resource will be consumed and the connected Actions are executed (see below). If the Player doesn't own the Resource (or the right amount), nothing happens.

**Warning:** the name of the Resource must be exactly the one that the single object are using, otherwise the system will not find them.

![Consume Resources](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/ConsumeResourcesAction.png)

Even though it's technically a Gameplay Action, this script can also have other Actions connected (effectively acting as a Condition script). The Actions are executed if the Resource is consumed.