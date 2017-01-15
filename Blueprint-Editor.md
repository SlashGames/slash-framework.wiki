Remember when we were talking about entity blueprints and how they can be serialized to arbitrary data formats? Unity can do this for you. In Unity, click _Slash Games > Windows > Blueprint Editor_. The editor will try to find your blueprint file and provide a list of blueprints to edit. You can add new blueprints, or modify existing ones by selecting them and adding or removing components, or editing the attribute table.

![](http://slashgames.org/framework/images/BlueprintEditor.png)

Note that you need to add the _InspectorComponent_ attribute to your component classes, and other inspector attributes, such as _InspectorInt_ or _InspectorString_ to the properties you want to expose to the editor.