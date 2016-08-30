Working together with the UI, the **Resource Attribute** transforms an object into a resource that can be accumulated (and possibly spent, see below).

###Accumulating Resources
When the Player touches an object that has a **Resource Attribute**, the object will be removed from the scene and will appear in the UI to symbolise the Player has picked it up. Collecting more resources of the same type will increment the counter in the UI.

![Resource and the UI](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/Resources%20Example.png)  
*The UI showing two resources (0 Coins and 1 Key)*

###Spending/Consuming Resources
With the aid of a **Consume Resources Action**, you can check if the Player has a specific Resource and consume it, and produce an action as a result. See the [component's description](https://github.com/UnityTechnologies/PlaygroundProject/wiki/Consume-Resource-Action) for more information.