In the context of this project, **Conditions** are components that verify if a specific condition occurs and, if so, produce some effect. In programming terms they could be seen as _if statements_, where a condition is evaluated, and if positive the resulting code is executed.

![ConditionInspector](https://dl.dropboxusercontent.com/u/4245674/variousimages_dontdelete/PlaygroundProject/ConditionInspector.png)  
*The Inspector of the Key Press Condition, with no Actions hooked*

Conditions can be of many different types (collisions, triggers, the press of a key... see the sidebar for details) but they all share the Actions block, where the developer can hook the actions they wish to happen when the condition is verified. All **Conditions** are contained in the `/Scripts/Conditions` folder.

##Resulting Actions
The effects a **Condition** can produce can be 1 or more, and belong to two types: **Gameplay Actions** and normal [UnityEvents](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html) (here dubbed _Custom events_).

###Gameplay Actions
**Gameplay Actions** are special scripts that mostly perform one action, but they don't do anything on their own unless a **Condition** invokes them. To hook a **Gameplay Action** to a **Condition**, developers need to add one of the **Gameplay Action** components to the object, then add a slot with the `+` button in the Gameplay Actions block, and finally drag the component in the newly created slot.

###Custom Actions
By ticking the _Use custom actions_ checkbox, another block will appear which allows the developer to hook any method to the **Condition**, just like you would do with a normal [UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html).

![CustomActions](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/ConditionCustomActions.png)  
*The block that becomes visible once Use custom actions is ticked*

Press the `+` button, hook in any object, and use their methods or modify their properties. This is obviously very powerful and allows for many different kinds of gameplay, but also more difficult to configure so try to use the simplified **Gameplay Actions** instead whenever possible.