**Area Conditions** are conditions script that require a Collider set as trigger to work. Whenever an object enters, exits, or stays in the trigger (depending on the type of the Condition, there are 3) the connected actions are performed.

![Condition Stay in Area](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/ConditionStayInArea.png)  
*The Inspector for the Stay in Area Condition*

There are three types of Area Conditions:
* **Condition Enter Area:** triggers when the objects enters the collider
* **Condition Exit Area:** triggers when the objects exits the collider
* **Condition Stay in Area:** triggers as long as the object is inside the collider, with the ratio defined by the Frequency parameter

You can filter objects by tag so that the actions only happen when a specific class of objects touches the collider by enabling the Filter By Tag option and choosing the relevant tag.

You can also make it so the actions are fired only once by using the Happen Only Once property.