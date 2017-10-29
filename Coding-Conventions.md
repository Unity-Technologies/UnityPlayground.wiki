The following coding conventions have been used throughout the project to facilitate the usage of the script components:
- Use RequireComponent to make sure they have added the right ones
- Duplicate collision code to work with colliders (OnCollisionEnter2D) but also triggers (OnTriggerEnter2D), to accomodate any collider setup
- Check if the UI is present, to allow the components to work even in games without UI

### A note on scripting your own components
Keep in mind that all scripts have custom Inspector. As such, if modified, Unity will probably throw errors. If you want to push the students into creating custom scripts, it is advised to **create new scripts from scratch** rather than modifying the existing ones.