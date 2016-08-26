This Action can be used to destroy the gameObject it is applied to, or the object it collides to. It's a good choice for bullets, traps, or any kind of weapon. A more sophisticate use could be in conjunction with the ConsumeResourcesAction to create doors that are opened (destroyed, in this case) only when the Player has a key in his inventory.

![Destroy Action](https://dl.dropboxusercontent.com/u/4245674/VariousImages_DontDelete/PlaygroundProject/DestroyAction.png)

The parameter Target allows to decide which object is destroyed in the collision. The DeathEffect parameter instead allows to add a prefab (a particle system, usually, sparks, blood, etc.) that is spawned where the object is destroyed.

**Warning:** don't forget to add a TimedSelfDestruct script to the effect prefab, or they will never be removed from the scene!