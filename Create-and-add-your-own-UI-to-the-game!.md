# How to add your own UI?

## Requirements

For this you will need :

- Unreal Engine at the same version that the game is running on (4.26) - You can find it on the Epic Game Launcher!

- A small experience with blueprint (It's really quick to learn, and it's more used if you want to create complex thing, but for now I will give you screen of all the blueprint you need)

- RE-UE4SS BPModLoader (you have it normally in the folder "mods" in your game if you already installed RE-UE4SS)

## How we will do that?

So to explain quickly how we will add our custom UI on the game:

    We will create a custom UI in Unreal Engine, package this with UE4 then implant this in our game with BPModLoader. It's primally BPModLoader that will manage our UI, but if you want to create a more complex UI (With button that react to action, etc) you will need to use some Blueprint and your own CPP Mod!

Don't worry, we will see how to do that step by step in some tutorials, for this one, we will not open VS2022 even once! =D



## Creating our UI in Unreal Engine

### Creating our project

We will first create our project in Unreal Engine (Version 4.26!) you just need to create a simple project in the engine, BUT be aware that we can't add custom plugin or assets that is coming from the epic store (as the game probably doesn't have them). So we need to import pure assets (.fbx, .obj, .mp3, .wav, .png, .jpg etc..) into our custom project if we want them to be added to the game.

When you're on the window to create the project, create a blank template project, then disable the start content, IF YOU WANT (it's not a required thing) you can set your project in C++ / Blueprint or just Blueprint. As we don't need C++ for this project, we will just create a plain blueprint project, you **NEED** to name it "TheBloodline" or else your mod will not work!

### Setup our project files

Now you're on the Engine Editor, and in the "content" folder that you can see at the bottom of the window, create a folder named: "Mods" then create a new folder inside the folder "Mods" that you will name the same name of your mod, here "Tutorial". These name of folder are VERY important as BPModLoader will check only in these folder. You will create ALL your custom object inside the tutorial 

Now in the "Tutorial" folder, create a new Blueprint of type "Actor" that you name "ModActor" (Same, very important that you name it like that) then create a WidgetBlueprint (inside User Interface) that you name like you want (Here I name it ModWidget).

### Create your UI - ModWidget

Open your widget, inside it, here you can create your own UI, for now we will just add a button that will open show a custom text on the screen, but for now we will create the button.

Add a button that we will name "BTN_Hello" and set it as a variable. For the position, use the anchor that is at the Right Bottom Corner and set the position X at [-100] and position Y at [-40], inside this button drag and drop a "Text" component, and set the text to be "Hi!" (You can set it as you want).

Then add another text but inside the "Canvas Panel", you can set the text you want, here I will simply set it to "The mod is working!", at the center of the screen.

Now we will hide this text inside it's properties, to do that:

    Behavior >> Visibility >> Colapsed

Then set it as a variable (next to his name on the right).

#### Make the button hide/show the text

Now that we have our custom UI, we will make so when we press the button, our custom text at the center of the screen has it visibility toggled on or off.

Go in the "Graph" in the top right corner of the window, inside the graph, delete all his content, then on the left click on "BTN_Hello", then click on green button on the left of "On Clicked". You will see that an event is created, we will now create a "Branch" block (click and hold on the empty arrow, then release your click on the grid somewhere, and search for "Branch") this is simply an "If / Else" in CPP.

Now drag and drop the "TextBlock_xxx" variable on the left, in the grid, then "Get TextBlock_xxx", this will create a new block, place it where you want, but near the event, now click and drag on the blue circle of the get, then drop on the grid, the search of "Is Visible", on this new block, link the red circle of the "Is Visible" to the red circle of the "Branch" block.

Now we will again get the "TextBlock_xxx", then click and hold, the drop on the grid the blue circle and search for "Set Visibility", this will create a new block that change the visibility of our text, do that another time.

The first block, link it to the "true" on the "branch" block, then the second on the "false". Only for the first, click on the white square written "Visible" then choose "collapsed".

We now have a button that should hide the text if shown, and show it if it's hidden!

#### Finished graph

![UE4Editor_ewRcsuZhzp](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/c96001ce-b3a0-44bc-ba7b-b84b1375b4f2)

#### Finished UI

![UE4Editor_JUQdw5rugy](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/9640e35b-222d-4c3a-9682-3adca6f14b88)

### Create the blueprint - ModActor

This blueprint will be used to show the UI once the game can, for your information, we will set it so every time that the game load the first time, or an save, the UI will appear, you just need modify what we will create so it will be shown only once! :)

So first open the mod actor, then go into "Event Graph", then delete all of the content of the blueprint, the right click -> search for "Add Custom Event...".

This will create a new custom event that you need to name: "PostBeginPlay" (fyi: You can name it PostBeginPlay / PreBeginPlay, or use the basic "begin play" event, but we will create our own PostBeginPlay for this tutorial) that you need to link to a new block, "create widget" then in this new block, in the "class" choose your custom widget (ModWidget here).

This will create an instance of your UI, now we need to load it on the player screen, for that, click and hold on the blue circle on the right, then drop on the grid, and search for "Add to Viewport".

In this block (or node) click on the arrow at the bottom, you should now see a "ZOrder", change it from 0 to 2.

Then it's done! Your custom UI should be ready to load once the game can!

#### Finished graph

![UE4Editor_ItCemzEp0C](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/28f31e2e-8448-4a4f-bf78-bddcd4304ef8)

### Create the packaged version of your mod

Now we need to create a .Pak file, don't worry, it's really easy!

What you need is to go back to the first window of the editor ( should be named "Untitled" by default) then click on: "File > Package Project > Windows (64-bit)" then the editor will ask in what folder sould your game once packaged go, I advice you to just create a folder named "Package" where your explorer just opened, then select it, confirm, and now, just wait until the editor say it's done! 

The first time could be long, but the other time should be more quick, even if it's hugely depends on your computer spec.

Once the packaging is done, right click on one of your created object (ModActor or ModWidget) then "Show in Explorer" then in the path at the top of the folder click on "TheBloodline", you should have now the "Package" folder that you created, open it, then "WindowsNoEditor" > "TheBloodline" > "Content" > "Paks" and now you should see your pak file of your project.

### Install the packaged mod

Now this file, you copy it and go in your game file (The Bloodline > Build 5.5.1 > WindowsNoEditor > TheBloodline), open "Content", "Paks", "LogicMods" and paste the file you copied in it, the name it: "Tutorial" (like the folder we created in our file "Mods" in the Engine Editor!).

Now go where you installed UE4SS, open the "Mods" folder, then open the "mods.txt", and replace the 0 by a 1 where "BPModLoaderMod" is.

Launch your game now!

You should see at the bottom right a small white button written "Hi!", click on it once, and now a text at the center of the screen should appear, if you click on the button again, the text should disappear!

#### Final result

When the middle text is not show

![TheBloodline-Win64-Shipping_iZSHDyJ6P4](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/b67e7161-c708-47ff-b6a2-8d501e3d1b18)

When the middle text is show

![TheBloodline-Win64-Shipping_ymNhy2mqG3](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/b65f7bba-2dcc-4446-a44f-081105284fec)


### Bonus content

Here a little bonus that I can give you, I got the permission from Milo (the developer of The Bloodline) for this, so a big thanks you to him :D

What the little bonus? All the image and texture I could find for now (07/02/2024) of the game, so you can create some UI with the same look the game has!

#### Just for your information:

These assets are **extracted** from the game **The Bloodline** and should be **ONLY** used to create your **mod for The Bloodline**, this and ONLY this!!!

If I find that some of you are using it for something else, I will delete these repository instantly, and no, I'm not joking! Milo has been cool with us, so now be cool with him! =D

https://github.com/Ward727a/the-bloodline-mods-assets