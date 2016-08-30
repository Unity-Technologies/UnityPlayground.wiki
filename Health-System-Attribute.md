The **Health System** is an **Attribute** script that allows a gameObject to have a health system of its own. The object doesn't need to be a Player, so you can create enemies that have health, walls that take a few hits to be torn down, etc.

![Health System](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/HealthSystemAttribute.png)  
*Inspector for the Health System Attribute*

The object starts with the health amount configured in the Health property. During gameplay, health can be lost or recovered by touching objects that use the **Modify Health Attribute** script, but it can never go above the initial value.