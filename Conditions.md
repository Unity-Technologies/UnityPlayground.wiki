In the context of this project, **Conditions** are components that verify if a specific condition occurs and, if so, produce some effect. In programming terms they could be seen as _if statements_, where a condition is evaluated, and if positive the resulting code is executed.

![ConditionInspector](https://dl.dropboxusercontent.com/u/4245674/variousimages_dontdelete/PlaygroundProject/ConditionInspector.png)

Conditions can verify different things (collisions, triggers, the press of a key...) but they all share the actions block, where the developer can hook the resulting actions.

###Resulting Actions
The effects a **Condition** can produce can be 1 or more, and belong to two types: **Actions** and normal [UnityEvents](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html).

- **Actions** are special scripts that reside in the `/Actions` folder. They mostly perform one action, but they don't do anything on their own unless a **Condition** invokes them.
- By ticking the _UseCustomEvent_ checkbox, another block will appear which allows the developer to hook any method to the **Condition**, just like you would do with a normal [UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html).

![CustomActions](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/ConditionCustomActions.png)