# ModEvents and ModEventHooks

To better support broadcasting events throughout a mod or multiple mods, the Mod Helper comes with 2 classes, ``ModEvent`` and ``ModEventHook``. They are based on Unity's ``UnityAction`` class due to it's simplicity and easy to understand nature. They are also ``Action`` based events, meaning you can use Delegates, Lambdas, and actual functions in your code.

Here's how it works. Lets say you wanted to make an event that happens every time the player looses health. This event would be called something like ``OnHealthChanged``. Having an event like that is convenient because you can constantly be notified if the health changes, helping your mods be more precise and accurate and possibly even running own code to change how much the health changed. The question is, how do you accomplish this kind of "event"? There are multiple ways to do this in C# but the best way would be one that allowed mod makers of any game to effortlessly create this type of "event" and have it just work, whether it's being used in a single mod or within a giant API mod with a massive amount of dependent mods. This is where ``ModEvent`` and ``ModEventHook`` come in. 

## Creating ModEvents and ModEventHooks
Making your own ModEvents and ModEventHooks is easy. It's best to make them class variables to keep them in scope, and it's best to declare them as ``IModEvent`` or ``IModEventHook``. The reason why is because there are shared and non-shared versions of mod events and mod event hooks. You may change from one to the other at any time. Since both shared and non-shared versions implement the ``IModEvent`` or ``IModEventHook`` interface, you can easily swap implementations without impacting the code for your mod or other mods since it's still ultimately the same type as before and using the same interface. You can find out more about Shared mod events lower on this page

### ModEvent Example:

```cs
IModEvent OnMainMenu = new ModEvent();
IModEvent OnMainMenuShared = new SharedModEvent();
```

### ModEventHook example
```cs
IModEventHook<int> OnHealthChanged = new ModEventHook<int>();
IModEventHook<int> OnHealthChangedShared = new SharedModEventHook<int>();
```
In the examples above you can see how you could create both regular and shared mod events. Its worth noting that you don't need to put "shared" in the name of the variable if it's a shard mod event. I just did that to help illustrate the difference in this specific example.

# Using a ModEvent
You can easily "subscribe" to a mod event in a few different ways. Remember that this is based on C#'s ``Action`` class and therefore you can use delegates, lambda, and actual functions.

The first is using ``AddListener`` or ``RemoveListener``, which looks like so:

### Lambda syntax:

```cs
OnMainMenu.AddListener(() => Logger.WriteLine("We just reached the main menu!"));
```

### Function syntax:

```cs
OnMainMenu.AddListener(MyMainMenuFunc);

private void MyMainMenuFunc()
{
    Logger.WriteLine("We just reached the main menu!");
}
```
-----

If you're more comfortable with programming, you may like using ``+=`` and ``-=`` syntax to add or remove listeners.

### Lambda syntax:

```cs
OnMainMenu += () => Logger.WriteLine("We just reached the main menu!");
```

### Function syntax:

```cs
OnMainMenu += MyMainMenuFunc;

private void MyMainMenuFunc()
{
    Logger.WriteLine("We just reached the main menu!");
}
```

# Using a ModEventHooks
ModEventHooks are essentially just 2 connected ModEvents. A ``Prefix`` mod event that's used before some code is run, and a ``Postfix`` mod event that's executed after some code is run. It's intended to be used with actual hooked game functions, and the "some code" I mentioned would be that hooked code. It gives you "before and after" options letting you decide the best time to run your mod's code. You can also use ``ModEventHook.IsFiring`` to tell whether or not we are in between a prefix/postfix, or in other words, if a prefix started but the postfix hasn't finished running.

To use them you'd do exactly what you'd do with a mod event, using AddListener or ``+=`` syntax. However there is one small difference, you need to specify whether you want to attach to the prefix or postfix. 

### Example:

```cs
OnHealthChanged.Prefix.AddListener(OnHealthAboutToChange);

private void OnHealthAboutToChange()
{
    Logger.WriteLine("The health is about to change!!!");
}
```

# Passing data into ModEvents and ModEventHooks
You can also pass important data into your mod events. For example, lets say you wanted to have a ``ModEventHook`` that executed when the player's health changed. You also wanted to pass in what what the new value of the health would be so it can be used in your hook. Here's how you'd do that:

```cs
// this is used to pass your value around between mod events.
EventParam<int> newHealth = new EventParam<int>();

// this is the actual mod event hook.
IModEventHook<int> OnHealthChanged = new ModEventHook<int>();

// pretend this is a hooked game function that changes the player's health.
private void SomeFunction()
{
    // Pretend the health is changing to 100. Set newValue to that so we can pass that to our mod events
    newHealth.value = 100; 

    // this causes the Prefix mod event to run along with the new value of the the health.
    OnHealthChanged.Prefix.Invoke(newHealth); 


    // pretend the actual player health changes here //


    // the newHealth variable may have changed after being passed into a prefix. Use that value instead.
    Player.Health = newHealth.value;

    // This invokes the Postfix mod event, after the health was changed.
    OnHealthChanged.Postfix.Invoke(newHealth);
}
```

If you notice, the code example above required the use of the ``EventParam`` class. This is needed because a ``Prefix`` should allow for the possibility of changing the original value. That would look like so:

```cs
// change the value to 1000 instead of whatever it would have been otherwise.
OnhealthChanged.Prefix += (newValue) => newValue.value = 1000;
```

or like this:

```cs
OnHealthChanged.Prefix.AddListener(MyHealthChangedFunc);

private void MyHealthChangedFunc(EventParam<int> newValue)
{
    // we can see what it would be if we don't change it.
    Logger.WriteLine($"The health is about to change to: {newValue.value}");

    // change the health to 1000 instead of whatever it was going to be before.
    newValue.value = 1000;
}
```

This is needed because of how C# works. The new player health will be an `int`, a value type. Meaning that if you change it in your hook it *will not* be passed back into the original game function. To combat this we need to use a reference type variable that will keep any changes you make to it. Since classes are reference types in C#, we use the ``EventParam`` class to hold our ``value``, what we want to set the value it. It will hold onto this new value and will successfully pass it back to the game.

You'll also notice in the code a few examples above we used:
```cs
// the newHealth variable may have changed after being passed into a prefix. Use that value instead.
Player.Health = newHealth.value;
```
This is necessary because in our prefix we changed the value from 100 to 1000. We need to somehow pass that change back to the game otherwise it will be like nothing happened. That is the purpose of this line. There are multiple ways you can accomplish this but at the end of the day you just need to somehow accept the changed value. While it's not necessarily needed to run your ModEventHooks, without it any changes you make to ``newHealth`` will be meaningless since they will not be passed back to the game.

## Extra info

- It's recommended that you declare your all of your ``EventParam`` as a class variable rather than declaring it within a function. Doing this saves resources since it doesn't need to be recreated every time the function gets called. Can you imagine how bad it would be if one was declared in an update function that ran every frame??? That's basically why you want to avoid the waste in resources and instead just reuse the same instance.
- Currently ``ModEvent`` and ``ModEventHook`` can support up to 5 parameters, or 5 ``EventParam``. So you could do up to something like: 
```cs
EventParam<int, bool, char, double, int> someRandomParam = new EventParam<int, bool, char, double, int>();
```

## SharedModEvent and SharedModEventHook
If you are working on a mod that will share code with other mods, like an API sharing code with dependent mods, it is best if you separate listeners by mod. Doing this prevents modders from accidentally or maliciously removing listeners from other mods. To this end you can use `SharedModEvent` or `SharedModEventHook`. They function exactly the same as their non-shared counterparts. The main difference is that under the hood, all listeners are separated by mod assembly. With this it would be impossible to get or modify listeners from other mods. With this said ``Invoke`` will still execute every listener from every mod, since this "shared" version is just to prevent messing with mod events and not to prevent firing them off.