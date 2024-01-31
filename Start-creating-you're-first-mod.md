### Table of contents
- [Before we begin](#BeforeWeBegin)
- [How the engine work](#EngineWork)
- [Getting the game instance](#GettingGameInstance)
- [The main function](#Function)
- [Call On function](#callOn)
- [Hook](#Hook)

---

# Before we begin
<a name="BeforeWeBegin"/>

So first, I advise you really to follow the [tutorial here](https://docs.ue4ss.com/guides/creating-a-c++-mod.html) but just some details:
- 1- In the part 2:5 >> There is no "Release" configuration, so you need to choose: "Game__shipping__64"
- 2- Once you have build you're mod as asked, to install it you will need:
- 2.1- To copy the "UE4SS.dll" that you can find in "MyMods\Output\Output\Game__Shipping__Win64\UE4SS\bin" and move it in you're game folder, example: E:\SteamLibrary\steamapps\common\The Bloodline\Build5.51\WindowsNoEditor\TheBloodline\Binaries\Win64
- 2.2- To copy the "dwmapi.dll" in "MyMods\Output\Output\Game__Shipping__Win64\proxy\bin" and same has the "UE4SS.dll"
- 2.3- If you have a "xinput1.3.dll" delete it, or it will cause some bug with "dwmapi.dll", as the "dwmapi.dll" do the exact same thing that the "xinput1.3.dll" but it's linked to the "UE4SS.dll"
- 2.4- Now you just need to follow what the tutorial on their site say (move you .dll mod file in mods/[ModName]/Scripts/main.dll)

# Know how the engine work
<a name="EngineWork"/>

Now you need to know how the engine work.. not all the details, just some details that will be nice to know:

### The game assets are duplicated
What I mean by that is that you have 2 types of "assets", the "static", and the "instanced". The static are the original asset, and are the "reference" to create the object. The instanced asset are the asset that you can see in-game, like the player sword, or the player inventory.

Example: When I'm on the main menu, my mod can access his instanced, and static type, but if I want to access the house in one of the city, my mod can only access his static type, because my game hasn't loaded it yet into the game, but once I'm in the game, I can access the house instanced and static type, but now I can't access the main menu instance, and If my mod try accessing it, the game will crash due to the fact that the menu doesn't exist anymore, due to the fact the game has "unloaded" the main menu.

Some things are never unloaded by the game because it contains important data (Like health, the player character, UI, etc..) like the Game Instance, and it's what we will try to get and edit!

# Getting the game instance
<a name="GettingGameInstance"/>

Now we will really start to code, the most "cool" thing if you want my opinion _(If we skip the many hours that I had taken breaking my head on my wall trying to find the solution that I will give you today)_.

To get the an object with UE4SS is little tricky due to the fact that even the game instance is not loaded at the start of the game, you need to wait to access the main menu before the game instance is loaded, so a way that I found is to make a loop until we found the Game Instance, but you can't just make a loop like that and be like "it's ok", certainly not! You will need to have a "Watchdog" so you're loop is not without limit, to make this, it's pretty easy, just declare 2 variables in you're class like that:
![devenv_JEsslahiYi](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/ac33ab38-5937-43cd-9a98-eb8a31e68f56)

The first variable is to specify a max at which our watchdog will "stop" our function, the second is the watchdog himself, this is the variable that we will increment at each try, once we hit the his limit, we will write an error in the console, and stop the function with a `return;`.

Now you can create a new variable just below them that will be called "HasUnrealLoaded" of type "bool" and with the default value "false":

![devenv_st1Ds6ZrEf](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/a2576ab5-fd44-441a-94b0-d7653de7b458)

This variable will be set to true only once the engine is ready, if we don't do that and we launch the tries, we will make instantly crash the game due to the fact that the function we will use are the function of the engine.

On the way, create a variable called: `hasTriedLoadGameInstance` stricly like "HasUnrealLoaded" and a variable named "GameInstance" of type "UObject*" (remember to #import <Unreal/UObject.hpp>).

You have these 5 variables now:

![devenv_FiEjHTzayj](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/6b97b8a1-822f-40a0-a2c8-19ee25d2bff1)

In our function `auto on_unreal_init(){}` we will set the variable "HasUnrealLoaded" to "true": 
![devenv_eNJuwYyRNj](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/46019966-ed23-4c8c-b632-476a2699898b)

This function is only launched when the engine is ready, and it's only launched once in all the lifetime of the mod.

Now you need to create a new function, this function is where we will try to find the game instance, call it "try_loading_game_instance()":
![devenv_8Lsi3rhvxA](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/4feb530a-4158-47d6-ba65-5756aba6e22c)

This is where we will set nearly all our code for now.

Then you will call this function inside `auto on_update()` - This function will run on each tick once the game is launch (once you start to see the intro video). To prevent the function to be called each tick (as we want to make a call to the function only each every 5s) we put the call to the function into the condition: `(!hasTriedLoadGameInstance)`:
![devenv_XLq1l099eZ](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/9c59040a-c73d-413d-96b1-202424c7ac68)

# The function
<a name="Function"/>

So now that we have the structure of the code, we can code the function.

First we will test if we have the engine available, like I said higher, if we don't have the engine, the function will crash the game instantly.
THEN, we will set the variable `hasTriedLoadGameInstance` to "true" so it prevent the function to be called again.
![devenv_uS3n4kIKFK](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/92cf3e95-fee6-4cd2-9379-9ae9fda2954a)

You can, if you want, add a little log message to say that the function is trying to get the game instance.

Now we will **try** to get the game instance (I write "try" due to the fact that we don't know for the moment if the game instance is instanced or not), to do that you will need to get the object from the memory of the game, but do not be scared, it's easy, you just need to write this:

`GameInstance = UObjectGlobals::FindFirstOf(STR("BP_PersistantGameInstance_C"));`

To split the line we get:
- `GameInstance = ` - We set the variable GameInstance with the returning value of the function
- `UObjectGlobals` - An global class that you can use to get the object with some functions
- `FindFirstOf` - Pretty self-explinatory for this but here is it: This function will get the first object that he can found with the provided argument
- `STR("")` - This small function is used globally to "format" the string given to an string that you can use for many function of UE4SS
- `"BP_PersistantGameInstance_C"` - This is the name of the object we want to get, you can find it with FModel and some exploration!

This function will return a pointer to the object if it can be found; or a nullptr if not!

![devenv_oxccxOzT91](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/9bda86ac-2f9d-43a6-8188-8f90224e20d5)

Now we need check if the GameInstance is not a nullptr, without this check we risk to make the game crash, for this simply write this:
`if(GameInstance != nullptr){}`

Then in this condition, you will call the function `call_onGameInstanceLoaded()` - **It's normal that you have an error here, as the function is not created yet, we are just preparing it, if you want you can pass this step, but don't forget to set it before building the mod!**

![devenv_XuFEt72XgL](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/8e56554e-d8cd-4707-98d1-06c80caefc43)

Now we will make exit the condition and put an `else{}` and in this `else` we will increment the watchdog by 1, then create a new condition that will check if the watchdog is superior or equal to the limit, if it is, we will need to call `return;`!

![devenv_V7hNbDqpWk](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/fe16b531-06c4-4d60-866b-a88fd99c3a57)

We will now exit the condition of the watchdog and use the function `sleep_for(5s)` (You need to import: \<chrono> & \<thread> to use it! Don't forget to write just before the class declaration: `using namespace std::this_thread` | `using namespace std::chrono_litterals` | `using std::chrono::system_clock`). This function will make the mod wait 5 seconds before continuing.

The imports needed: 

![devenv_DoVhfXHdVB](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/4028a562-c054-4a20-b964-d8c9d3fa4e74)

Now we just need to call the function itself `try_loading_game_instance();` as I said before, the watchdog is VERY IMPORTANT due to that! So it's not indefinitely called, so even if the developer rename the `BP_PersistantGameInstance_C` to something else, you're mod will not make the game do a loop until the crash of it.

now close the `else`, now our function should look like that:

![devenv_PfPCiJb16c](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/3d3d4f38-34de-4166-ae0f-c53a1952cecc)

Congrats! You just retrieve the Game Instance of the game! 😃

# call_onGameInstanceLoaded();
<a name="callOn"/>

Now we need to create the `call_onGameInstanceLoaded` function, here you have 2 choices for this function:
- Create a function that will used the GameInstance in it directly.
- Create a function that will call other function to do the task.

Due to the fact that I find the 2nd way more maintainable, more readable and more "open" I will show you this choice, but you can do the first, even if I encourage you to use the second way!

So now you will create a function that is called `call_onGameInstanceLoaded`, and in it, simply call the non-existant(for now) function `hook_LoadPlayerData();`.

![devenv_rLyqDKZweS](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/8b3bf5c7-4d80-46a2-af27-56d9819949e8)

Now you will create again a new function called `hook_LoadPlayerData` and now I will explain what we will do:

- We will make so once a save is loaded, the max health of the player will be put to, example, 5000HP, **So please, don't do that on your actual save that you want to keep normal, I CAN'T SAY FOR NOW IF IT'S WITHOUT RISK!!!**.

And once you created this function, create again 2 new **static** functions each called:
- `hooked_PreLoadPlayerData(UnrealScriptFunctionCallableContext& Context, void* VGameInstance)` - We will use it to edit the data BEFORE the game instance can get it (at the moment I write these lines, I don't know exactly how it's work, so test if you want to!) 
- `hooked_PostLoadPlayerData(UnrealScriptFunctionCallableContext& Context, void* VGameInstance)` - We will use it to edit the data AFTER the game instance can get it.

Imports the needed import if your arguments type are not valid!

So in the function `hooked_PostLoadPlayerData` we will convert the `VGameInstance` from the type `void*` to the type `UObject*`:

`UObject* localGameInstance = StaticCast<UObject*>(VGameInstance);` - The only utility of the `StaticCast` function is to convert the given variable to the type we write in the `<  >`. Be aware that even if the given parameter is not an `UObject*` if you ask the `StaticCast` to convert it, it will be converted, but once you try using any of the function given to you by the `UObject` class, your game **WILL** crash.

![devenv_caLaUmZ7Ih](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/4dae4822-a5f7-4bf4-bc4e-5dd2f83d9662)

Now we will get the property `Max Health` contained in the GameInstance, to do that simply write this:
`float* MaxHealth = gameInstance->GetValuePtrByPropertyName<float>(STR("Max Health"));`

For an explanation:

- `float* MaxHealth` We create a new variable called `MaxHealth` of that will contain a pointer to a `float`
- `gameInstance->` We use an arrow here due to the fact that we use a pointer, and not an object, to call the function
- `GetValuePtrByPropertyName<float>` We ask the GameInstance to find us an property that is contained by him and to return it in the type `float` but as the name suggest with the `Ptr` it's not a float but an pointer to a float (In short: The function give us a reference to the property Max Health of the GameInstance)
- STR("Max Health") - Simply the name of the property we want to get

![devenv_viMWeJih70](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/32258a1e-cce8-40ef-ad1d-4c44108f799b)

Now like **every time** we get a pointer from a function, we check if it's not nullptr with:
`if(MaxHealth == nullptr) return;`

And just after this check we can write `*MaxHealth = float(5000);` to set the `Max Health` of the player to 5000HP.

This function is finished BUT we will need to make something so when the GameInstance load the player data, these function are called!

# Hook an function to an object function
<a name="Hook"/>

To do that we will go back to the function `hook_LoadPlayerData` and at first we will write:
`UFunction* saveLoopFunction = GameInstance->GetFunctionByName(STR("LoadPlayerData"));`

This function will literally do what his name is, get you the function named "LoadPlayerData" and return the pointer of the function.

![devenv_OTqGdvcF3n](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/c97b8a25-7ee2-4ef5-be7c-74553579aae8)

Now in this function we will need to create 2 new variables:
- `UnrealScriptFunctionCallable preHook = hooked_PreLoadPlayerData;`
- `UnrealScriptFunctionCallable postHook = hooked_PostLoadPlayerData;`

These variable are a needed thing for the next function, like I said, I don't have every explanation, just do that each time you want to hook to an function like I done. (You can name them as you want, but the type NEED to be this)

![devenv_NYjvKgPsqL](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/dc4a84b6-d594-43aa-ab17-512cde055931)

Now that we have them, we can finally hook the `LoadPlayerData` function to our function:
`UObjectGlobals::RegisterHook(saveLoopFunction, preHook, postHook, GameInstance);`

Explanation:
- `UObjectGlobals::RegisterHook` - We ask UE4SS to hook us on the function "saveLoopFunction" with 2 functions (preHook, and postHook), and the "saveLoopFunction" is contained inside the "GameInstance"

![devenv_rkvNGLbQif](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/19e2034b-a61d-4375-9642-1a15dae7f9f2)

Now that this is done, build your mod, add it to you're game like you do every time, and here you go! You just need to load a save a first time, then save, exit and reload!

# Final Result
[You can see the final result right here!](https://github.com/Ward727a/the-bloodline-mods/tree/master/wiki/tuto/Start%20creating%20you're%20first%20mod)