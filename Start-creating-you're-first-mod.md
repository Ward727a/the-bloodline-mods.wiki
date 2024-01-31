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
- 2.4- Now you just need to follow what the tutorial on their site say (move you .dll mod file in mods/[YoureModName]/Scripts/main.dll)

# Know how the engine work
<a name="EngineWork"/>

Now you need to know how the engine work.. not all the details, just some details that will be nice to know:

### The game assets are duplicated
What I mean by that is that you have 2 types of "assets", the "static", and the "instancied". The static are the original asset, and are the "reference" to create the object. The instancied asset are the asset that you can see in-game, like the player sword, or the player inventory.

Example: When I'm on the main menu, my mod can access it's instancied, and static type, but if I want to access the house in one of the city, my mod can only access it's static type, because my game hasn't loaded it yet into the game, but once I'm in the game, I can access the house instancied and static type, but now I can't access the main menu instance, and If my mod try accessing it, the game will crash due to the fact that the menu doesn't exist anymore