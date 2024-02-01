# OUTDATED

As I was working on how I could render this more easy, I found a better way, for now this tutorial is outdated due to this specific reason:
- If you use this method, you can't have multiple mods that include custom type, as you need a specific version of the UE4SS.dll for each mods that use custom type.

I will update this ASAP but for now I'm working on other thing!

*Don't be scared, the change are just some little change here and there, but it's the same thing on many points, so if you really want to learn how to do it, do it, but come again here after some time to update you :)*

---

Hi! Today we will see how you can create you're very own type.

As you know (maybe) you can create variable that use some unreal object like: UObject, AActor, etc.. but if you trying to get some more advanced object like UTextBlock, or UButton, you will see a problem right here: Even if theoretically these two object inherits from UObject in the Unreal doc, you can't use this type to access these object, due to the fact that - from what I know - UE4SS work with offset and each object as their own object, the offset are like address that is needed to know where to get X or Y, and some object as their own offset for each property due to the fact that the offset of UTextBlock that inherits from UObject is moved because UTextBlock add more property, so when you try to do a `GetFullName()` on them, you're game will crash because UE4SS is trying to look in an address that is not the good address.

So the solution here: You need to create you're own object!

I see you making an ugly face, but don't fret, it's not as hard as you can think, it's even pretty easy (for the basic object, for the complex it's a little more tricky but we will not see this today!).

We will see today to create a custom type for UTextBlock and use the `SetText` function we can find in the Unreal docs.

First create 2 files in you're mod solution that you will name: `UTextBlock.h` and `UTextBlock.cpp`, then you will move them:
- `UTextBlock.h` -> `Unreal/include/CustomType` Create a new filter named `CustomType` if needed
- `UTextBlock.cpp` -> `Unreal/src/CustomType` Same, create a new filter name `CustomType` if needed

To make it clear from the start: The `CustomType` name is **not a hard need** it just to make it clear for you that it's not a type coming from UE4SS, but you **really need to move the file in the Unreal** or else it will not work!

(Here I named my filter `UnrealTypes` but it's the same, has I said)

![devenv_Q1bkn061Ly](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/88367f94-f192-4d21-8d03-2ced91435b66)

![devenv_uPI7IrN8QF](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/c4e9137b-0d89-46df-b51d-142101e5bdc1)

Now open you're `UTextBlock.h` and simply delete all the content of it as we will recreate all of it.

First type `#pragmaonce` then on the next line you will includes 2 files: `UObject.hpp` and `FText.hpp`.
As I said before, `UTextBlock` inherits from `UObject` and we will need the `FText` to create our function!

Now write `using namespace RC;`, and you will then open a new namespace like that:
`namespace RC::Unreal{}` and it's **inside** that you will create you're class!

First I need to explain you something about Unreal Engine: Even if in the official doc, the object is name `UTextBlock` the class that is found in the Engine skip the U and just name it `TextBlock` and it's **VERY IMPORTANT** the we name our class the same as the class that we find in the engine, or else the next part will not work.

Now in you're namespace, you will type this:
`class RC_UE_API TextBlock : public UObject{}`

`RC_UE_API` is needed, don't ask me why, it's like that, I don't know, the `public UObject` is to say that our `TextBlock` is inheriting from `UObject`.

Inside of you're new class you will type:
`DECLARE_EXTERNAL_OBJECT_CLASS(TextBlock, UMG)`

Yes, full in uppercases, and without the `;` at the end!

The `UMG` at the end is where we can found the object inside the engine, to know that you will need to [head towards the official UE Doc (in 4.26 Version!) of the UTextBlock object](https://docs.unrealengine.com/4.26/en-US/API/Runtime/UMG/Components/UTextBlock/) and you can see in the `module` at the top of the page `UMG`, it's how we can know what we need to type that (You can do a CTRL+Left click on the UMG to know what can be written).

Just after you're `DECLARE_EXTERNAL..` you will write the function that will be used to `SetText`:
`auto SetText(FText InText) -> void;`

---

OK! Now you are maybe in the situation where you ask yourself "Why this name? How can it be used? Where can I find this information?" I will respond this:
- "Why?" -> Simply due to the fact that it's like that in the official doc
- "How?" -> Official doc :)
- "Where?" -> .. Yes, you know now, Official doc! :D

As you can see, to create a new type, you will really need to know how to read the official Unreal Engine doc, without this, you can't create you're own type, and you will need to wait for someone to create the type and publish it somewhere :)

---

Here is the final result of you're UTextBlock.h:

![devenv_m1RPdSD9zL](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/67241441-e072-485f-a414-d3a79aa85ae3)

---
Now that you typed this function, head towards you're second file, `UTextBlock.cpp` and you can keep everything in it, after all, there is only the `#include "UTextBlock.h"` and we will need it.

You will add many include here, so add these:
`#include <Unreal/UClass.hpp>` - `#include <Unreal/UFunction.hpp>` - `#include <Unreal/BPMacros.hpp>` - `#include <FText.hpp>`

The first three are an hard requirement to create a new type, the last one is due to the function `SetText` that we need to create.

now that you have the five include, type:
`namespace RC::Unreal{}`

Inside this namespace, write `IMPLEMENT_EXTERNAL_OBJECT_CLASS(TextBlock)` same has the last one in full uppercase, full uppercase, no `;` at the end!

Below it, you will start to create the content of you're `SetText` function, it will be special but you will see, it's easy!

First:
`auto TextBlock::SetText(FText InText) -> void {}`
This is only a function declaration, the `-> void` is the type of the return we want, as we don't want any return, we set it to void.

inside the function:
`UE_BEGIN_NATIVE_FUNCTION_BODY("/Script/UMG.TextBlock:SetText")`

---

OK, now I see you again ask me why, how, where, don't worry, here are the response:
- "Why?" - Because we need to ask UE4SS to get the function inside the engine
- "How?" - We will see that once we finished this function ;)
- "Where?" - Here is coming the real question, where do you need to go to know what to type inside, why did I say to you to type `/Script/UMG.TextBlock:SetText`? Here you have only one solution: Open you're game with UE4SS GUI Console, the go inside LiveViewer, and you will need to search, By example here I wanted to know what function I can use for the `TextBlock` class of the module `UMG`, so I simply typed in the search bar:

`UMG.TextBlock:` then I searched for the good function, you can also just go to the official doc, get the function here and type the string, but well, I prefer this solution, so even if the developers of Unreal Engine name it differently in the engine for X or Y reason, I get the good name, and not the false one!

---

For you're information: don't type any `;` until I say it for now!

Now below that, you will type `UE_COPY_PROPERTY(InText, FText)` then below it `UE_CALL_FUNCTION()`

Now you are probably asking what the use of the function so here is it:

- `UE_BEGIN_NATIVE_FUNCTION_BODY("/Script/UMG.TextBlock:SetText")` - We ask UE4SS to get the function at this path and give it to us
- `UE_COPY_PROPERTY(InText, FText)` - Then we ask UE4SS to set the **first** arguments of the function with the content of our argument `InText` and with the type `FText`
- `UE_CALL_FUNCTION()` - and finally we ask UE4SS to execute this function with the argument we given to it!

Ok now you can type the `;`, but NOT AT WHAT YOU'VE WRITTEN!! On the next line that we will write!

---

Here is the final result of our `TextBlock.cpp`:

![devenv_LAHFuUBt2F](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/4700dd3f-6b4c-4e87-9697-68b9fa268f61)

---

Ok, that we have all the file needed, we will need to do one last thing before you can use as you want:

Say to UE4SS what the Unreal Engine class it need to set for our class, so go inside the file `TypeChecker.cpp` inside `Unreal/src` and you need to go at the line ~108 where we can see:

![devenv_xnMqKWRuhu](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/787f79a4-ada2-41a8-973d-65356383fd7f)

And you just need to look at these line, copy them and change what is needed to change for you're class..
Here you go:

First line to type below the red square: 
`UClass* text_block_ptr = UObjectGlobals::StaticFindObject<UClass*>(nullptr, nullptr, L"/Script/UMG.TextBlock");`

Then the second line, just below what we written:
`TextBlock::StaticClassStorage = text_block_ptr;`

You should have that:

![devenv_TnPFvLIbrn](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/431455c3-0840-447c-9291-a6810b896188)

Now remember to include you're `UTextBlock.h` inside the `TypeChecker.cpp` file:
`#include <UTextBlock.h>`

AND IT'S DONE! You have you're new class ready to be used, all you need to do is creating you're mods using this class, build it, and just a little thing:

Move again the UE4SS.dll that will be build with you're mod to you're game folder so you're class don't make everything crash! :)

---

As every time you can find the file that we created in this repo, inside the folder "Tuto" :)