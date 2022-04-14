# Mod Attributes
This page contains info relating to the ``ModAttrAttribute`` class in the Mod Helper.

## Attributes in C#
Our goal as mod makers is ultimately to write the most powerful and dynamic code we possibly can. It can be difficult to achieve that when there are endless ways to accomplish any given task. One of the solutions you can chose is making your own custom Attributes. An ``Attribute`` is a class built into C# that lets you add unique features to existing code. 

Example:
```cs
[CustomFunctionAttribute] // this is the attribute
public void ExampleMethod()
{

}
```
In the example above, we have a custom attribute called ``CustomFunctionAttribute``. This attribute adds some custom behavior to our function and it can be really useful depending on what we want to do. Those familiar with C# should be aware of them and capable of using them. The issue is however that if you decide to use them you will need to a decent amount of work to get things going. You'll have to create your own class that inherits from ``Attribute`` and define the logic. After you'll have to figure out how to load it for each type of custom attribute. This isn't horribly difficult but it does require about an hour of prep work to do well and is way too tedious to do every time. This is why the Mod Helper boasts a special Custom Attribute class called ``ModAttrAttribute``

## ModAttrAttribute
``ModAttrAttribute`` is a custom Attribute class built into the mod helper. It is an ``abstract`` class that must be inherited to be used. Doing so gives the ``ModAttributeLoader`` the ability to see your custom attribute and automatically load it. Using this abstract class requires you to implement an ``OnAttributeLoaded`` method. When the ModAttributeLoader loads all custom ModAttributes, it automatically calls this ``OnAttributeLoaded`` method, allowing mod makers to specify what should happen when this attribute gets recognized. Effectively what you're left with is a custom Attribute class that is automatically loaded for you *and* makes it pathetically easy to control what it should do when it's loaded.

If your mod has a class that inherits from ``ReloadedMod``, the ModAttributeLoader is automatically used on your behalf to load any ``ModAttrAttribute`` for you. The loaded attributes are then stored in a list ``ReloadedMod.LoadedModAttributes``. You can also use ``ReloadedMod.TryGetModAttribute()`` to try getting a loaded ``ModAttrAttriubte`` while casting it to it's respective class.

Example:
```cs
bool isSuccess = TryGetModAttribute<CreateNewAttribute>(out var attributeInstance);
```
The example above is using one of the custom attributes that use ``ModAttrAttribute`` and is provided by the mod helper. With this, adding ``[CreateNew]`` to any class will automatically cause it to create a new instance of the class. This can be extremely useful if you're working on a big project and want certain classes to automatically instantiate. Below is an example of using this attribute:
```cs
[CreateNew]
public class MyClass
{

}
```
Attributes are so nice because simply adding ``[CreateNew]`` will cause everything else to happen automatically. It is extremely convenient, which is why the mod helper has so much support for them.

## Dependencies
Some mod attributes may depend on others. For example, lets say I had 3 classes using the ``[CreateNew]`` attribute mentioned above. Each one depended on the last one in order to function properly. To make this work, the mod helper lets you specify which ones should be loaded before this one.

Example:
```cs
// this has no dependencies and will not load in any specific order
[CreateNew]
public class Player
{

}
```
```cs
// this depends on Player, therefore it must be loaded after Player
[CreateNew(dependencies: typeof(Player))]
public class Inventory
{

}
```
```cs
// this depends on Player and Inventory, therefore they must be loaded after both of them
[CreateNew(typeof(Player), typeof(Inventory))]
public class InventoryItem
{

}
```
The code examples above illustrate several classes using the ``CreateNew`` ModAttribute provided by the mod helper. Player will be loaded first since the other two depend on it. It's worth noting that when I say "loaded first" I mean any and all ``ModAttrAttribute`` in the Player class will be loaded first, and once all of them have finished (including any nested dependencies they may have), then the rest will load. Additionally, any ``ModAttrAttribute`` without any dependencies will be loaded first in no particular order. This is because it's not only easier to code under the hood, but because the first dependent will always have zero dependencies, the ``Player`` example above shows this well.