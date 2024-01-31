### Table of contents
- [Before we begin](#BeforeWeBegin)

---

# Before we begin
<a name="BeforeWeBegin"/>

So first, I advise you really to follow the (tutorial here)[https://docs.ue4ss.com/guides/creating-a-c++-mod.html] but just some details:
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

Some things are never unloaded by the game because like the Game Instance, and it's what we will try to get and edit!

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

Now we will 