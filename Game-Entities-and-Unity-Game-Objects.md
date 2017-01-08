Usually, you’ll want to use Unity as your level editor. You can create a connection between your Unity game objects and your game logic by adding an _EntityConfigurationBehaviour_. This script will create a game entity using the selected blueprint and configuration.

[TODO: Add image image2015-12-27 12:35:12.png]

At runtime, you can access the id of the entity created by the script with the EntityConfigurationBehaviour.EntityId property. We will take a look at a code example for this in a minute. Furthermore, you might have noticed the EntityGameObjectMap script attached to the Game prefab. This behavior provides an indexer to access Unity game objects associated with given entity ids.

The inspector shows the entity id as well.

[TODO: Add image image2015-12-27 12:35:24.png]