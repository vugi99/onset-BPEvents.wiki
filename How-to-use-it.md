## Dev setup
* Download the plugin source from releases
* Put the plugin source in Documents/Unreal Projects/OnsetModding/Plugins
* Also put the package in your packages folder

## How to use it
* To call an event you need to make a function in your blueprint to search for the LuaEvents actor : make something like the "GetLuaEventsActor" function in the LuaEvents_Actor blueprint in the LuaEvents plugin
* Then you need to CHECK if the returned value is valid because the package may not be loaded or the Actor may not be spawned (Don't use this function too early)
* Then when the returned value is valid, you call the function "CallEvent" using the returned value
* WARNING : Don't use ":" or ";" in the event name or in the Arg and the Arg can't be empty
* Then just do in lua :
```
AddEvent("Event", function(arg)

end)
```
* Note : You just need to pak your plugin not the LuaEvents plugin
* WARNING : the event is NOT called directly when you call this function (example : if you make a button that is destroyed when you press it using blueprints and that the player quickly press it multiple times, the event to destroy it will be called multiple times so you need to check if the button is still valid)