**Gameplay Actions** are special scripts that mostly perform one action, but they don't do anything on their own unless a **Condition** invokes them. They usually accept some parameters, which can be configured in their Inspector.

![CreateObject](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/CreateObjectAction.png)  
*A simple Action that instantiates an object from a Prefab*

They're all located in the folder `/Scripts/Conditions/Actions`, to underline their dependency from the **Conditions**.

##Actions calling other Actions
In rare cases (like the ConsumeResourcesAction) a **Gameplay Action** can have an Action block just like **Conditions**. This is usually because the **Action**, when called, will also perform some kind of check and - if the check is verified - will call additional **Actions**.

![ConsumeResourcesActions](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/ConsumeResourcesAction.png)  
*The Consume Resource Action showing the Actions block typical of Conditions*

This way the developer can create some refined gameplay by chaining **Actions** together, more or less as if he was using nested *if statements*.