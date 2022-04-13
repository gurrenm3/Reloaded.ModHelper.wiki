# ModEvents and ModEventHooks

To better support broadcasting events throughout a mod or multiple mods, the Mod Helper comes with 2 classes, ``ModEvent`` and ``ModEventHook``.

Here's how it works. Lets say you wanted to make an event that happens every time the player looses health. This event would be called something like ``OnHealthChanged``. Having an event like that is convenient because you can constantly be notified if the health changes, helping your mods be more precise and accurate and possibly even running own code to change how much the health changed. The question is, how do you accomplish this kind of "event"? There are multiple ways to do this in C# but the best way would be one that allowed mod makers of any game to effortlessly create this type of "event" and have it just work, whether it's being used in a single mod or within a giant API mod with a massive amount of dependent mods. This is where ``ModEvent`` and ``ModEventHook`` come in. 

