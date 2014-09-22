This page needs screenshots and a fair bit of refinement.

1. From the Content Browser menu select New->Blueprints->Klawr Blueprint.
2. Enter a name for the new Blueprint, e.g. CowHealthComponent
3. Select a previously created C# script component type from the tree, or create a new one.
To create a new C# script component type:
  1. Press the Create New Script Type button.
  2. Enter the filename for your new C# script, this will default to the name of the Blueprint.
  3. Enter the location for your new C# script, this is relative to the game project directory, and should be outside the Content directory. The default is the Scripts directory (will be created if it doesn't already exist), but you can also set the location to the Source directory (if your project has one), or Source\Scripts, or any directory within the aforementioned directories (excluding Content).
  4. Press OK to create the Blueprint.
  5. The C# scripts assembly will be rebuilt and reloaded, you can then select the C# script component from the script types tree.
4. Press the OK button to create the Blueprint.
5. The new Blueprint script component can now be attached to an actor, just open or create an actor Blueprint and add your Blueprint component to it on the Components page. Note that UnrealEd seems to automatically remove "Component" from class names of components when displaying them in the component list in the Blueprint editor, so if you named your Blueprint "CowHealthComponent" it will probably show up as "CowHealth".
6. You can now edit the C# source for you script component and UnrealEd will rebuild and reload your component shortly after it detects changes to the source. **(This should be documented)**
7. Drag and drop the actor Blueprint into the scene and launch PIE, the TickComponent() method in your C# script component class will be invoked every time the component is ticked.