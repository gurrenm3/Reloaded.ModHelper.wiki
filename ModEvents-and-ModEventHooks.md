# ModEvents and ModEventHooks

To better support broadcasting events throughout a mod or multiple mods, the Mod Helper comes with 2 classes, ``ModEvent`` and ``ModEventHook``. They are based on Unity's ``UnityAction`` class due to it's simplicity and easy to understand nature. They are ``Action`` based events, meaning you can use Delegates, Lambdas, and actual functions in your code.

Here's how it works. Lets say you wanted to make an event that happens every time the player looses health. This event would be called something like ``OnHealthChanged``. Having an event like that is convenient because you can constantly be notified if the health changes, helping your mods be more precise and accurate and possibly even running own code to change how much the health changed. The question is, how do you accomplish this kind of "event"? There are multiple ways to do this in C# but the best way would be one that allowed mod makers of any game to effortlessly create this type of "event" and have it just work, whether it's being used in a single mod or within a giant API mod with a massive amount of dependent mods. This is where ``ModEvent`` and ``ModEventHook`` come in. 


## Using a ModEvent
You can easily "subscribe" to a mod event in a few different ways. Remember that this is based on C#'s ``Action`` class and therefore you can use delegates, lambda, and actual functions.

The first is using ``AddListener`` or ``RemoveListener``, which looks like so:

### Lambda syntax:

```OnMainMenu.AddListener(() => Logger.WriteLine("We just reached the main menu!"));```

### Function syntax:

```
OnMainMenu.AddListener(MyMainMenuFunc);

private void MyMainMenuFunc()
{
    Logger.WriteLine("We just reached the main menu!");
}
```
-----

If you're more comfortable with programming, you can also use ``+=`` and ``-=`` syntax to add or remove listeners.

### Lambda syntax:

```OnMainMenu += () => Logger.WriteLine("We just reached the main menu!");```

### Function syntax:

```
OnMainMenu += MyMainMenuFunc;

private void MyMainMenuFunc()
{
    Logger.WriteLine("We just reached the main menu!");
}
```

## Using a ModEventHooks
ModEventHooks are essentially just 2 connected ModEvents. A ``Prefix`` mod event that's used before some code is run, and a ``Postfix`` mod event that's executed after some code is run. It's intended to be used with actual hooked game functions, and the "some code" i mentioned would be that hooked code. It gives you "before and after" options letting you decide the best time to run your mod's code.

To use them you'd do exactly what you'd do with a mod event, using AddListener or ``+=`` syntax. However there is one small difference, you need to specify whether you want to attach to the prefix or postfix. 

### Example:

```
OnHealthChanged.Prefix.AddListener(OnHealthAboutToChange);

private void OnHealthAboutToChange()
{
    Logger.WriteLine("The health is about to change!!!");
}
```
