<img src="https://github.com/MadrigalGames/TractionPointModding/blob/main/Images/Workshop_header_x2.png" width="100%">

This wiki contains documentation for modding the video game [Traction Point](https://store.steampowered.com/app/1485840/Traction_Point/), developed by [Madrigal Ltd.](https://www.madrigalgames.com/) Traction Point is designed to be easily moddable, allowing players to create new levels, vehicles, gameplay features and potentially complete custom scenarios for others to enjoy.

## Rules for modders

With great power comes great responsibility. When creating mods for Traction Point, you need to understand and agree to these rules:

* Just as mods have the ability to add/change things, they can break existing functionality. Keep that in mind, and do your best to keep the player experience as frictionless as possible.

* Don't create mods containing adult-only, offensive or obscene content. Traction Point is not the platform for that kind of content.

* When you create a mod, you acknowledge that Madrigal is not responsible for the mod and/or any harmful activity caused by running the mod. See [WASM vs. native code](#wasm-vs-native-code) for more information on how to properly sandbox your mod code to make it safer for players to run.

* Your mod is not allowed to bypass any DRM or otherwise attempt to make Traction Point playable without an original copy of the game. At the time of writing, Traction Point has not been released, but you can join the Madrigal [Discord Server](https://discord.gg/k8CxSpsCnB) to get access to a pre-release version of the game, which you can use to run/develop your mods.

* Your mod must not make any additions, deletions or modifications to the files of the original game installation.

* Your mod may only include source code and/or data files that you have the right to use. You are responsible for respecting the copyrights and trademarks of companies and individuals, including other modders.

* To make mods for Traction Point you will need to use the [Basis modding SDK](https://github.com/MadrigalGames/BasisModdingSDK) (for building the code) and the [Basis Toolbox](Basis-Toolbox) (for building the data). Both of these packages are released under a non-commercial license.

* Madrigal reserves the right to change these rules at any time without prior notice.

Also, keep in mind that if you upload your mod to the Steam Workshop, you must agree to the [workshop terms of service](https://steamcommunity.com/sharedfiles/workshoplegalagreement).

We hope the above rules make sense. They are there to make modding and using mods for Traction Point safe and fun for everyone. If you have any questions, we encourage you to reach out. See [madrigalgames.com](https://www.madrigalgames.com/) for contact information. With that out of the way, let's get started!

> [!WARNING]
> Traction Point is still in development. **The modding SDKs will be updated along the way and there will be breaking changes, causing your mods to need fixing/updating.** That said, we will try to make the update experience as smooth as possible.

> [!NOTE]
> At the time of writing, not all development tools have been released. For example, the level editor is not released yet, and will arrive in a future update of the tools package.

## Where to get help

This wiki is written to get you started creating mods for Traction Point quickly, and over time it will get filled out with more in-depth information about specific topics. However, there will no doubt be times when you want to ask a question or get feedback on something, or perhaps show off something cool you have created before publishing the full mod.

The Madrigal [Discord Server](https://discord.gg/k8CxSpsCnB) is the place to go for both help requests and feedback. Check out the #modding channel in particular. The discord server is also a great place to discuss the game in general, as well as indie game development, gaming, music...or, you know, the weather. We're a friendly bunch. Come say hi!

> [!NOTE]
> Anxious to get started? For a step-by-step guide on how to build a mod, check out [Building the Flying Scout example mod](#building-the-flying-scout-example-mod).

## The anatomy of a Traction Point mod

A Traction Point mod is a folder of related files that the game can load. The mod, when loaded, adds new content to the game or change existing content by adding new code and/or data to the game. Mods can be categorised into three groups:

1. **A data-only mod**, ie. a mod containing data files only. Eg. a mod can contain a new level which has new meshes and textures. The level can contain scripts triggering things as the player drives through the level. Eg. the player enters a trigger volume -> a gate opens. This is all considered to be data. Data is packaged into **Resource Packs**, files with a `.bp4` file extension.

1. **A code-only mod**. The First-person Camera example mod is a code-only mod, because it only contains logic, no new data files. Code is packaged into shared libraries (`.dll` files) or WebAssembly modules (`.wasm/.aot` files). Throughout this documentation, files containing the mod runtime code are simply called "libraries" regardless of their exact format.

1. **A mod containing both code and data**. The Flying Scout example mod is one such mod, because it contains both the new code for allowing the vehicle to hover and fly, as well as meshes, textures and sounds for the jet engines.

The game doesn't make any particular disctinction between the three types. It simply loads any data files and/or libraries it can find in the mod folder. Eg. a data-only mod can be turned into a data/code mod by adding a library file to the mod's folder.

<img src="https://github.com/MadrigalGames/TractionPointModding/blob/main/Images/flying_scout.png" width="100%">

As an example, let's take a look at the Flying Scout example mod's folder contents:

```python
flyingscout\
    flyingscout.wasm # The library containing the code for the mod
    flyingscout_res.bp4 # The resource pack containing the data for the mod
    mod.json # The mod metadata file
```
By copying this folder into the game's `mods` folder, the game will recognize it and allow you to enable it from the mod manager. This is how you can test a mod before publishing it. But let's not get ahead of ourselves here.

The mod's data files sit in a folder called `flyingscout`. This is the **ID** of the mod. Every mod has its own ID which **needs to be unique among all mods enabled simultaneously** in the game. Because of this, it is recommended to prefix the mod ID with a creator tag, something like: `johndoe_supercoolmod` to make sure it is unique. Two mods with the same ID can be published to the Steam Workshop, and they can even be subscribed to at the same time, but the game will only load one of them (and complain in the mod manager log about it).

The mod can have, at most, one library file which **needs to have the same name as the parent folder, ie. the mod ID**. In the example above, the library file is called `flyingscout.wasm`. If the mod has both a `.wasm` and a `.dll` file, the WASM module takes precedence. See [WASM vs. native code](#wasm-vs-native-code).

The mod can also have any number of resource pack files, ie. `.bp4` files. The resource packs **need to have names beginning with the mod ID**. In the example above, the resource pack's name begins with the ID and ends with `_res`. If the mod had another pack file it could, for example, have the name `flyingscout_res2.bp4` or `flyingscoutmeshes.bp4`.

The last file in the above example is the mod metadata file, ie. `mod.json`. This file, which always needs to be present, and always needs to have the name `mod.json`, contains information about the mod.

```
{
	"id": "flyingscout",
	"name": "Flying Scout",
	"author": "Madrigal Ltd.",
	"version": "1.0",
	"url": "https://www.madrigalgames.com",
	"description": "This mod adds a flying scout GameObject type called 'Vehicles/FlyingScout'.",
	"env_version": 1
}
```

The two most important fields are `id` which should once again contain the ID of the mod, and `env_version` which specifies the "modding environment version number". This number is increased if the modding environment changes enough that mods need to be repackaged regardless of their content. The other fields are informational, but should always contain valid values to avoid confusion.

> [!NOTE]
> Mods containing code also need to use up-to-date modding SDK versions to be usable. These version numbers are independent of the `env_version` and are likely to change more often than the `env_version`. More about SDK version numbers later.

The values in the `mod.json` file are independent of the values used to publish a mod onto the Steam Workshop, but the mod creator should try to keep the two in-sync as closely as possible to avoid confusion. The in-game mod manager always reads the values from the `mod.json` file, regardless if the mod is published or installed as a local mod.

Now that we know that a mod consists of a folder containing a few files, the rest of the wiki is concerned with creating those files and getting them into the hands of other players.

## Getting started

What you need to get started depends on the type of mod you want to create. Roughly speaking, it depends on if you want to create data (resource packs), code (libraries), or both.

If you want to create new data, ie. meshes, textures, sounds, particles, scripts, levels etc., you will need:
* The [Basis Toolbox](Basis-Toolbox), a collection of tools used to build the data for the game.
* A text editor, for editing text files like the `mod.json` file.
* Any DCC tools you are planning to use, such as [Blender](https://www.blender.org/) for creating 3D models, [GIMP](https://www.gimp.org/) for editing textures etc.

If you want to write code for your mod you will need:
* [Zig](https://ziglang.org/), the programming language used to make the game as well as mods for it. [Which version?](Zig-Version)
* A code editor. If you don't know which one to use, go with [VSCode](https://code.visualstudio.com/) and the [Zig extension](https://marketplace.visualstudio.com/items?itemName=ziglang.vscode-zig).
* The [Basis modding SDK](https://github.com/MadrigalGames/BasisModdingSDK).
* The source code for [Meanslib](https://github.com/MadrigalGames/TractionPointModding/tree/main/MeansLib) (found in this repository).

Traction Point uses Madrigal's **Basis game engine**. Some of the tools used to make the game are made available to modders in what is called the [Basis Toolbox](Basis-Toolbox). At the time of writing, the Toolbox only contains a small subset of the tools used to create the game. New releases of the Toolbox will make more tools available to modders. The tools in the Basis Toolbox are made for PCs running Windows 10/11. They might also run through emulators like WINE, but it is not officially supported.

In order to build the code for your mod you need to link your code to the [Basis modding SDK](https://github.com/MadrigalGames/BasisModdingSDK) which provides you with the game engine APIs, as well as [Meanslib](https://github.com/MadrigalGames/TractionPointModding/tree/main/MeansLib) which contains code shared between the game and the mods.

> [!NOTE]
> "Means" is the project name of Traction Point and you'll see it all over the codebase. In other words, "Meanslib" can be thought of as the "Traction Point library", ie. a library containing all sorts of functionality related to the game.

The recommended way to get started modding the game is to take one of the example mods and copy the folder into a new location. Then, rename the folder and the files within it according to your new mod.

## Example mods

In [ExampleMods/](https://github.com/MadrigalGames/TractionPointModding/tree/main/ExampleMods) you'll find the complete work folders of a few example mods that you can use as starting points for your own mods. In this context, "work folder" means the folder containing all of the source files used to develop the mod. Some mods have two work folders; one for the code and another one for the data. Let's take a look at one such mod, the "Flying Scout" mod.

```python
flyingscout\
    code\ # Code work folder
        src\
            main.zig
            flyingscout.zig
            mod_controller.zig
            ...
        build.zig
        build_utils.zig
    data\ # Data work folder
        flyingscout_res\
            _work\
                scout_jetpack.blend
                scout_jetpack_edge_highlights.png
                scout_jetpack_painted_details.png
                ...
            map_rings\
                map_rings.basislevel
                map_rings.binlevel
                ...
            scout_jetpack.fbx
            scout_jetpack_diffuse.png
            flyingscout.timbre
            ...
        build_data.bat
    build\ # The built code and data is placed here
        flyingscout.wasm
        flyingscout_res.bp4
        mod.json
```

The `code\` folder contains the Zig source code for the mod. It contains a standard [build.zig](https://ziglang.org/documentation/master/#Zig-Build-System) file which means that you can build the code by running the `zig build` command in that folder. The built code is put into the `build\` folder (flyingscout.wasm in this case). Don't try to build it just yet though. We'll need to set up a few things first (in the next section).

Similarily, the `data\` folder contains all of the data source files for building the resource packs for the mod. Any folder created in `data\` will become a resource pack. In other words, the `flyingscout_res\` folder and any data files inside of it gets packaged into `flyingscout_res.bp4`.

As you can see, the `flyingscout_res\` resource pack folder contains data files in "standard" formats (FBX, PNG etc.). These will get converted into optimized runtime formats as part of the build process. More on that later. The folder also has a subfolder called `_work\`. This is a special name which is set to be ignored by the build script. We'll get into how that works later, but for now, just be aware that you can put anything into a folder called `_work\` and it will be ignored by the converters. Eg. you can have a png file in there and it wont get converted into a runtime texture format when building the resource pack. It is a convention to have work files for DCC tools like Blender in `_work\` folders which is why it contains a blend file + a set of png files for different "painted layers" of the jetpack texture. These are only used in Blender, and we don't want them included in the mod runtime files.

For building the resource packs, an example `build_data.bat` file is provided for your convenience but it needs some tweaking to work, which we'll do in the next section. When the tweaks have been made, running the .bat file builds the data and places the resulting resource pack files in `build\`. If we created a new folder called `flyingscout_res2\` and put some data files in it, running the .bat file would also produce a `flyingscout_res2.bp4` next to the first one.

The `build\` folder should look familiar to you, as it contains the very same files as in the mod folder we looked at in [The anatomy of a Traction Point mod](#the-anatomy-of-a-traction-point-mod). In other words, to install the mod you just need to copy the folder into the game's `mods` folder and rename it to the ID of the mod, in this case `flyingscout`.

## Building the Flying Scout example mod

Let's run through the process of building the Flying Scout example mod, step-by-step. This will get you familiar with the process, plus it's a great way to make sure you have all the necessary tools set up properly.

1. Start by installing [Zig](https://ziglang.org/). See [this page](Zig-Version) for information on which Zig version to use. I recommend adding zig.exe to your PATH env variable.
1. Download the [Basis Toolbox](Basis-Toolbox) and install it somewhere where you can find it later, eg. `C:\BasisToolbox`.
1. Download or clone this repository into a folder on your harddrive, eg. `C:\TractionPointModding`.
1. Download or clone the [Basis modding SDK](https://github.com/MadrigalGames/BasisModdingSDK) repository into a folder on your harddrive, eg. `C:\BasisModdingSDK`.
1. Delete the files `flyingscout.wasm` and `flyingscout_res.bp4` from the `build\` folder of the example mod, eg. `C:\TractionPointModding\ExampleMods\flyingscout\build`. We will rebuild these files.
1. Building the data:
    * Open the Basis Toolbox's `Converters\` folder, eg. `C:\BasisToolbox\Converters`. Here you will find two folders starting with a double-underscore, `__tools` and `__scripts`. Copy them into the mod's data folder, eg. `C:\TractionPointModding\ExampleMods\flyingscout\data`.
    * Open the `build_data.bat` file, also found in the data folder, in a text editor and replace `<ASSET_SERVER_FOLDER_PATH_HERE>` with the actual path to the asset server folder, eg. `C:\BasisToolbox\AssetServer`.
    * Run the `build_data.bat` file to build the data for the mod. You should once again see the `flyingscout_res.bp4` file in the `build\` folder.
1. Building the code:
    * Open the `build.zig` file, found in the mod's code folder, eg. `C:\TractionPointModding\ExampleMods\flyingscout\code`.
    * Update the constant `SdkPath` with the path to the Basis modding SDK folder, eg. `C:\BasisModdingSDK`.
    * Update the constant `MeansLibPath` with the path to the Meanslib folder, eg. `C:\TractionPointModding\MeansLib`.
    * From the mod's code folder, run the following command to build the code: `zig build`. You should once again see the `flyingscout.wasm` file in the `build\` folder.

You can now make changes to the mod, change its name and ID in the `mod.json` file, etc. When you want to rebuild the data simply run the `build_data.bat` file again, and when you want to build the code just execute `zig build` from the code folder. In the next section we'll look at how to actually use the mod in the game.

> [!NOTE]
> What's up with those folders starting with a double underscore? Those are folders used by the Basis data conversion pipeline and they all live in the mod's data folder. Normally you don't have to care too much about them, but we'll quickly go through what they are here.
> * **__tools** - This folder contains converters and utilities used when building the resource packs. The latest version of this folder can be found in the [Basis Toolbox](Basis-Toolbox) package. When updating from a version of the modding SDK to the next you should also make sure to update this folder in the data folder of your mod. If you are using VCS, it's up to you if you want to add these to your repository or not.
> * **__scripts** - This folder contains the `pipeline.lua` script which specifies which converters are to be used with which source data files. Eg. it might specify that the mesh converter is to be used to convert `.FBX` files into the runtime mesh format. You can add your own converters here and if you are using VCS you might want to add this file to your repository, but make sure to check for updates to the base script when updating from a modding SDK version to another. This file looks like a Lua file, but [it actually isn't one](https://www.youtube.com/watch?v=Wvm_CvkxZC4).
> * **__cache** - This folder is created by the asset server when building the data. It keeps cached versions of all resources around, so that you don't need to reconvert everything when you make a small change. If you want to make a full reconversion, you can delete this folder and it will be recreated next time you run the `build_data.bat` file. Don't add this to your VCS.
> * **__settings** - This folder stores settings for the asset server. It is mostly not used when making mods.
> * **__temp** - This is a temporary writable folder created by the asset server for use by the converters. If you delete this folder it will be recreated next time you run the `build_data.bat` file. Don't add this to your VCS.

> All folders in the mod's data folder with names *not* starting with a double underscore are considered to be resource packs, meaning they will get converted into `.bp4` files when the mod data is built.

## Installing and enabling mods

Now that we know how to build the Flying Scout example mod, how do we use it in the game? As long as you have the folder containing the built mod you can install it by copying it into the so called `mods` folder of the game installation.

Let's find the path to the `mods` folder. Launch the game and press `Shift+F11` to enable the debug overlay, then `Shift+F8` to show the menu bar at the top.

> [!NOTE]
> The mod manager UI is work-in-progress. At the time of writing, you need to use a mouse and a keyboard to use it. The final Mod menu is coming at a later date. It will work with a gamepad and won't require going through the debug overlay.

<img src="https://github.com/MadrigalGames/TractionPointModding/blob/main/Images/mod_manager_menu.png">

Clicking on "Mod Manager" in the menu will show you a window which looks something like this:

<img src="https://github.com/MadrigalGames/TractionPointModding/blob/main/Images/mod_manager1.png">

The mod manager is currently empty, but it shows you the path to the `mods` folder and lets you open it by clicking the link.

To install the Flying Scout mod we built in the previous section, copy the `build` folder into the `mods` folder and rename it according to the ID of the mod, in this case `flyingscout`, then restart the game. The mod manager should now look something like this: 

<img src="https://github.com/MadrigalGames/TractionPointModding/blob/main/Images/mod_manager2.png">

The game has found the mod and shows the "source" as the `mods` folder (as opposed to the Steam Workshop). Click "Enable" to let the game know we want to load the mod. If you have several mods loaded at the same time, you can change their order by using the up/down arrow buttons in the mod manager. This affects the load and update order of the mods. Certain mods might depend on other mods and it might be necessary to load mods in a certain order to fulfil the dependency requirements.

Mods are only ever loaded at startup, so you need to restart the game once more to load the mod:

<img src="https://github.com/MadrigalGames/TractionPointModding/blob/main/Images/mod_manager3.png">

The mod's status is now "Loaded" which means that it is in use.

> [!IMPORTANT]
> If you can't see your mod in the mod manager, make sure you have properly renamed its folder (eg. from `build`) to the ID of the mod. If the mod manager finds an issue with a mod it writes about it in the log. Click the Log header to expand it and read the log text.

### Local vs. Published mods

Mods loaded from the `mods` folder are called "Local" mods. Mods can also be "Published" and loaded from the Steam Workshop. The game looks for Steam Workshop mods on startup and lists any mods you have subscribed to (and downloaded) in the mod manager. If you have subscribed to a mod while also having that mod locally installed in the `mods` folder, the local mod takes precedence (with two mods being "the same" meaning that their IDs match). That is how you can work on a mod locally without having to unsubscribe from it.

<img src="https://github.com/MadrigalGames/TractionPointModding/blob/main/Images/mod_manager_menu3.png">

You can publish and update your already published mods from the Steam Workshop mod wizard built into the game. You can find the wizard in the "mods" menu, as shown above.

<img src="https://github.com/MadrigalGames/TractionPointModding/blob/main/Images/mod_manager_menu4.png">

## WASM vs. native code

The Traction Point modding SDK is very powerful. In fact, it might be considered **too powerful** in the sense that mod creators wanting to cause harm to players can hide malware or other nasty surprises inside their mods. This is not a problem unique to Traction Point. Any game which allows mod creators to run arbitrary code in their mods can be used to deliver malicious code onto players computers.

Because of this, most games use *code sandboxing* to prevent untrusted code from doing things it shouldn't do. In Traction Point this is done by compiling the mod code to **WebAssembly (WASM) modules**, ie. `.wasm` files. The game then uses a WebAssembly runtime to execute the WASM module in a safe way where the mod code is not allowed to run any code not explicitly made available to it. In other words, it cannot open any files or network connections, or otherwise access data outside of the mod environment.

Mods can also be compiled into **native code**, ie. `.dll` files. In this form, the code is executed directly by the operating system, just like the code of the actual game. This means that the mod can do virtually anything it wants, including opening files and network connections, without telling the user.

Whether or not to compile the mod code to WASM is set using a constant in the `build.zig` file:

```cpp
// Build the library as a WASM module, as opposed to a native library? Can be overridden with -Dbuild-as-wasm=[bool]
const BuildAsWASM = true;
```

By default, only sandboxed (ie. WASM) mods are allowed to run, but you can allow running native mods from the mod manager:

<img src="https://github.com/MadrigalGames/TractionPointModding/blob/main/Images/mod_manager3.png">

There are a number of reasons why you might want to run native code mods. At the time of writing, only about 70% of the modding SDK is exposed to WASM. Depending on what you want your mod to do, your only option might be to compile it as a native dll. We are aiming to expose about 90% of the SDK to WASM, meaning only a few things mods shouldn't need to touch will be unavailable to sandboxed mods.

For example, at the time of writing, physics joints aren't available to WASM mods yet:

```cpp
pub fn PhysicsJoint_setBreakForce(cppPtr: basis.CppPtr, jointType: u32, force: f32, torque: f32) void {
    if (isWasm) {
        @compileError("PhysicsJoint_setBreakForce not implemented for WASM yet.");
    } else {
        basis.bindings.fp._PhysicsJoint_setBreakForce(cppPtr, jointType, force, torque);
    }
}
```

If you get a compiler error about `X not being implemented for WASM yet` you know what it means. For now, your only option is to set `BuildAsWASM` to false and let us know that you need a certain function to be exposed.

Another reason to use native code is to be able to debug your mod during development. When building a native mod, you not only get a `.dll` file generated for you but also a `.pdb` debug symbol file. You can then put a breakpoint inside your mod code and run the game through a debugger to be able to step into your code and see what it does.

Finally, there is a little bit of overhead to running sandboxed code through WASM, so mods doing particularily heavy calculations might benefit from using native code.

> [!IMPORTANT]
> If you decide to publish a mod as native code, be aware that players need to explicitly allow native mods to run for your mod to be loaded. If possible, it is preferable to publish your mod as a sandboxed WASM mod.

## Launch parameters

If you somehow manage to break your game installation by loading a broken mod, having incompatible mods loaded at the same time, or simply like to play an unmodded game for a bit, you can prevent the game from loading any mods with the following launch parameter:

```
-LoadMods:false
```

When launched with the above parameter set to false, the game will still scan for and bring mods into the mod manager where you can enable/disable and reorder them, but no actual mod code or data will be loaded and the game will play just like an unmodded game.