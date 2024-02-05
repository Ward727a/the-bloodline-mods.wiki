# Why use custom types?

Once you want to create mods that edit other thing that the UE4SS allow you, you will come to a problem: How can I edit a TextBlock? How can I use this native Unreal function?

Well for that you need to know how to create a custom type!

# Let's code

## Create the needed files

For now you will need to have 4 files:

- dllmain.cpp

- dllmain.hpp

- UTextBlock.cpp

- UTextBlock.hpp

If you don't have them (normally you only have `dllmain.cpp`) create them!

## dllmain.hpp

In this file you will need to add some lines:

If you use VS2022, you probably already has `#pragma once` on the first line, if you don't have it, add it, it's a required thing by CPP, so just add it.

The now we will need to declare publicly our "definition", for that we will need to add these lines:

`#ifndef MY_AWESOME_MOD_API`

`#define MY_AWESOME_MOD_API __declspec(dllexport)`

`#endif`

These line are only here so we can use `MY_AWESOME_MOD_API` in our `UTextBlock.cpp` and `UTextBlock.hpp` so we can link our custom type definition to our mod.

You can close this file

### Final result - dllmain.hpp

You should have this in your `dllmain.hpp`

![devenv_zm1yNeNlLf](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/38508e93-f926-4352-8bd1-8cbec7b30300)

## UTextBlock.hpp

This will be where we declare our custom type.

### Includes

Like `dllmain.hpp` you need to have `#pragma once` on the first line, then you need to include:

- `<dllmain.hpp>`

- `<Unreal/UClass.hpp>`

- `<Unreal/UFunction.hpp>`

- `<Unreal/BPMacros.hpp>`

- `<FText.hpp>`

The first is to include the file we created at first, then we include some object that coming with UE4SS and the last include is so we can create our function `SetText` to call the native function.

### Namespaces

Now we need to use some namespace for some QOL:

- `using namespace RC;`

- `using namespace RC::Unreal;`

These are only so you don't need to type `RC::xxx` and `RC::Unreal::xxx` when you need to use object that are in these namespace (so they are not needed but I advise you to add them!).

### Class declaration

Once these 2 things are done, we can start creating our custom class, first:

`class MY_AWESOME_MOD_API TextBlock : public UObject`

We set the `MY_AWESOME_MOD_API` to link our class to our mod so we can after link this class to the Unreal Native Class.

We then inherit from the object `UObject` (If you look on the Unreal Documentation, you can see that `UTextBlock` is inheriting not only from that, but from multiple Unreal Native Class, but we don't need to type each of them, as the main inherit is `UObject`).

### Class contents

Now in this class `{}` you first type:

`private:`

`friend class MyAwesomeMod;`

`DECLARE_EXTERNAL_OBJECT_CLASS(TextBlock, UMG);`

To explain you quickly:

`private:` - We set this due to the fact that it's required by UE4SS

`friend class MyAwesomeMod;` - This is so our class from our `dllmain.cpp` so this class can use the private and protected function/variable from our `TextBlock`

`DECLARE_EXTERNAL_OBJECT_CLASS` - This line is defined by UE4SS, it's used to add automatically every needed function and variable, the first arguments `TextBlock` is the class we just created, BE AWARE THAT THE NAME OF THE CLASS **NEED** TO BE THE SAME AS IN UNREAL ENGINE, to be sure, go check in the GUI Console of UE4SS, type "UMG.TextBlock" and you can find it. The last argument `UMG` is the module where we need to search it, here `UMG` as Unreal Engine define it here. Just check the Unreal documentation for that!

Now you will exit the private by adding:

`public:`

And below that we will declare our custom function, but first, some explanation.

#### Native Unreal Function

You will use the native function from the game engine, to use it UE4SS will search the game for them, but as UE4SS can't link to every function due to some technical limitation, we need to be sure that UE4SS can access them, for that you will need to go in the GUI Console and search : "UMG.TextBlock:" and normally you will have a list of functions, and somewhere you can find "UMG.TextBlock:SetText", if you find it, you can use it! If you can't find it, sorry but you can't use it :(

Now for the arguments, you need to go on the official Unreal documentation -> UTextBlock, then search for the function SetText and you need to look the arguments that the function ask, here it's asking for "FText InText", so we need to create a function the need as an argument "FText InText".

Then you can check what the function return, and we can see that it's returning nothing, so our function need to return "void" (= nothing in CPP). 

#### Create our function

We will declare our function by typing:

`auto SetText(FText InText) -> void;`

As said in my explanation, our argument are `FText InText` and it's returning `void`.

WARNING: You're variable name **need** to be the same as show in the doc, if it's not the same, UE4SS will not be able to make the link!

You can now close this class!

### Final Result - UTextBlock.hpp

![devenv_2d4iSYx0Nb](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/41198ef4-685b-42bb-a170-76f607f5d964)

## UTextBlock.cpp

This is where we will create the content of our class and function that we declared in `UTextBlock.hpp`.

### Includes

First you need to include the file we just created:

- `"UTextBlock.hpp"`

### Method

Now we need to declare a custom UE4SS method, so add this just below our include:

`IMPLEMENT_EXTERNAL_OBJECT_CLASS(TextBlock);`

This is a custom method that will add all the needed thing, be sure to use the same class name as you created it in the header file (`UTextBlock.hpp`).

### Function content

Then we will create the function content of our `SetText`:

`auto TextBlock::SetText(FText InText) -> void{}`

So this is the declaration of our function, so CPP can know what function we are adding content, now in the `{}` we need to add the following:

`UE_BEGIN_NATIVE_FUNCTION_BODY("/Script/UMG.TextBlock:SetText");`

`UE_COPY_PROPERTY(InText, FText);`

`UE_CALL_FUNCTION()`

First line: We declare to what function UE4SS need to link to our function, here "/Script/UMG.TextBlock:SetText" - Why this? Well search this line in the GUI Console of UE4SS, and you should see it!

Second line: We ask UE4SS to link the first argument of type `FText` of the function `SetText` named `InText` to OUR argument `InText` of type `FText`.

Then last line: We just ask UE4SS to call the function with the given data.

Now you can close this function and close this file.

### Final Result - UTextBlock.cpp

![devenv_xMpX1Hc8mX](https://github.com/Ward727a/the-bloodline-mods/assets/50712170/7f7e03f5-9383-49e6-9f66-3968aba3bb6b)

## dllmain.cpp

In this file, we already have our class of our mods (`MyAwesomeMod`), in this class we will ask make the link between our class and the native class of Unreal Engine

### includes

We will includes:

- `<UTextBlock.hpp>`

- `<iostream>`

### Function content

create a new function, call it as you want, but here we will call it `ImportCustomType`, here is the declaration:

`void ImportCustomType(){}`

and in this function (in `{}`) we will add these lines:

```cpp
void ImportCustomType()
{
    try{
        UClass* customClass_ptr = UObjectGlobals::StaticFindObject<UClass*>(nullptr, nullptr, "Script/UMG.TextBlock");
        
        if(customClass_ptr == nullptr){
            Output::send<LogLevel::Error>(STR("{}[{}] Error when trying to import a custom type, the pointer to the path \"Script/UMG.TextBlock\" is a nullptr!\n"), ModName, ModVersion);
            return;
        }
        
        TextBlock::StaticClassStorage = customClass_ptr;
    }
    catch (std::runtime_error err){
        std::cout << err.what() << std::endl;
    }
}
```

To resume:

First we create a `try` block so even if we get an error, we don't crash the game.

In this try block, we get the pointer (the memory address) of the Unreal Class and register it in our `customClass_ptr` variable of type `UClass*`.

By security we check if our variable is not pointing to nothing, if it is, we stop the function, and printing an error message.

Then we set the variable `StaticClassStorage` of our custom class to the address of the native class with our variable `customClass_ptr`

    Here I see you coming "Hey! I never created this StaticClassStorage", yes! But the method DECLARE_EXTERNAL_OBJECT_CLASS has created it! (this is also why we added the `friend class MyAwesomeMod`)

Then if an error occur we catch it with `catch (std::runtime_error err)` then print it IN THE CONSOLE (not the GUI but the console in black and white) with `std::cout << err.what() << std::endl;` (this is a native CPP function).

### Call it

Now you can call this function when the unreal engine is active, so you can put it in the function `on_unreal_init()` or anywhere you want, BUT be sure to use this function only when or after the `on_unreal_init()` function is called, not before, or it will doesn't work!!

### Final Result - dllmain.cpp

For this file, I will not show the final result (due to the fact that my dllmain.cpp is hugely modified and it will not help at all), but if you created the function as I ask you to, so it's all good! Your custom type is created!

## Now?

Ok, so now I see you coming "Nice I got a custom type, but how can I use it?" well I really want to answer you, but not now! I will create another tutorial for that due to the fact that this tutorial is longer enought like that! But you can already check in the repo for in the "It's alive!! mod" folder ;)