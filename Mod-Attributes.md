# Mod Attributes
Our goal as mod makers is ultimately to write the most powerful and dynamic code we possibly can. It can be difficult to achieve that when there are endless ways to accomplish any given task. One of the solutions you can chose is making your own custom Attributes. An ``Attribute`` is a class built into C# that lets you add unique features to existing code. 

Examples:
```cs
[CustomFieldAttribute] // this is the attribute
public int playerExp;
```
```cs
[CustomFunctionAttribute] // this is the attribute
public void ExampleMethod()
{

}
```
```cs
[CustomClassAttribute] // this is the attribute
public class ExampleClass
{

}
```
Those familiar with C# should be aware of these and capable of using them. The issue is however that if you decide to use them you will need to a decent amount of work to get things going. You'll have to create your own class that inherits from ``Attribute`` and define the logic. After you'll have to figure out how to load it for each type of custom attribute. This isn't all that difficult but it's way too tedious to do every time. This is why the Mod Helper boasts a special Custom Attribute class called ``ModAttrAttribute``