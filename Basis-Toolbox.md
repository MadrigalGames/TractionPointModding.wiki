The Basis Toolbox is a collection of tools developed by Madrigal Ltd. and used internally to make games. While many data file formats used by the Basis engine are standard formats (eg. `.png` files for images and textures, `.fbx` files for meshes etc.) other file formats are proprietary and specific to the Basis game engine. In many cases, the tools found in the Toolbox can be used to modify those files.

> [!NOTE]
> At the time of writing, the Toolbox only contains a portion of the tools used to build Traction Point. More tools will be added to the Toolbox in future versions of the package.

## Download

The Basis Toolbox is released under a non-commercial license. Read through the license agreement before using any of the tools in the package. The package is delivered as a self-extracting installer. To uninstall the toolbox, simply delete the installation folder.

- [Basis Toolbox 2026.12.0](https://www.madrigalgames.com/packages/BasisToolbox_2026_12_0.exe)
- [Basis Toolbox 2026.6.0](https://www.madrigalgames.com/packages/BasisToolbox_2026_6_0.exe)
- [Basis Toolbox 2025.11.0](https://www.madrigalgames.com/packages/BasisToolbox_2025_11_0.exe)

## What is included?

The installation folder for the Basis Toolbox contains sub-folders for different tools and utilities. Below, we list the ones included in the most recent version and briefly explain what they are used for.

### TimbreEditor

__NOTE! As of version 2026.12, Timbre is no longer used by Traction Point. Download the [byProd editor](https://www.byprod.io/) and use that instead.__

Timbre is Madrigal's audio design tool and playback runtime. The Timbre Editor uses a node-based approach to audio design, letting you create sound effects, music, foley etc. by connecting different audio sources together into a node graph and driving parameters and signals at runtime through code.

<img src="https://github.com/MadrigalGames/TractionPointModding/blob/main/Images/timbre_editor.png">

Modders can add audio to their mods by creating a so called **additive Timbre project** and loading it at startup through C3 code. The [Flying Scout 
example mod](https://github.com/MadrigalGames/TractionPointModding/tree/main/ExampleMods/flyingscout) uses Timbre for the jet engine sound. You can find the project files in `data/flyingscout_res/_work/audio`. The C3 code for loading the additive project is in `mod_controller.c3`.

### Converters

This folder contains converters and scripts used for converting source data into the corresponding runtime format. See [Building the Flying Scout example mod](https://github.com/MadrigalGames/TractionPointModding/wiki#building-the-flying-scout-example-mod) for more information about the converters.

### AssetServer

When creating a game using the Basis game engine, source data files are kept inside a folder called a "work folder". The Basis Asset server keeps track of file creations, deletions and modifications in this folder and automatically converts files into their respective runtime formats using the configured converters (see above). It can then serve the converted data over network connections to running games, and it can be used to build resource packs, `.bp4`files, for final deployment.

<img src="https://github.com/MadrigalGames/TractionPointModding/blob/main/Images/asset_server.png">

The Asset Server can also be run in commandline mode. For example, it can be asked to convert all source data in a work folder into runtime form, and then the make resource packs out of the data. The batch file used in [Building the Flying Scout example mod](https://github.com/MadrigalGames/TractionPointModding/wiki#building-the-flying-scout-example-mod) does exactly this.