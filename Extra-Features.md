# VSCode Build Tasks

Since this project is intended for VSCode, we may as well use it to its full potential.

Included in this repository is a `.vscode` folder. It contains three files: `launch.json`, `tasks.json`, and `settings.json`. The first sets up the Papyrus debugger - a complex affair I won't get into here. The second one, `tasks.json`, provides a few automated tasks to simplify compiling your project. The third, `settings.json`, is typically used to configure your VSCode Workspace settings, but in this case, we will use it to pass variables to `tasks.json`.

To get `tasks.json` working, we must first fill in `settings.json`. Change the `NAME`s to the ones you'd prefer, and change the `PATH`s to where you previously installed your tools.

Currently, this project includes five tasks. You can run any of them through Quick Open (Ctrl+P), typing in 'task' (or clicking on Run Task), and choosing from the drop-down. Let's go over each one.

## pyro: Compile Project

The task itself is quite simple. It passes the given values through to Pyro, which then uses Caprica as it sees fit. 

## Serialize project

This command converts the `.esp` files into `.yaml` files under the corresponding folders (named after the `.esp`). It also runs the `Lint ESP` command, which sorts some inconsistently serialised values.

You should run this command before you commit your code.

## Deserialize

This converts the `.yaml` files into an `.esp`.

You should run this command before you make any changes to the `.esp` and before you launch the game with the mod enabled. 

As tempting as it may be, I recommend against editing the `.yaml` files directly. It's far more consistent and usually faster to use `xEdit` to directly change the `.esp`.

## Lint ESP

All this does is sort Script Properties in the `.esp`. Without this, making changes in there results in the Script Properties being shuffled around, and this makes it harder for `git` to find what changed.

This is run automatically when `Serialize project` is invoked.

## Build All

This runs `pyro` and `Serialize project`. This is the default build task - you can run it with `Ctrl+Shift+B`.

## Run Mutagen scripts

Runs the script contained in `main.csx`. It's invoked automatically whenever `Lint ESP` is invoked and, therefore, whenever `Serialize Project` is invoked. If you don't plan on using these scripts, you can stop them from running by deleting `Run Mutagen scripts` from `Lint ESP`'s `dependsOn`.

# GitHub Actions

A nifty little script can be found in `.github\workflows\build-release.yml`. Its purpose is to automate building and publishing releases of this mod - every single time you commit a change, it outputs a completed, publishable package.

Every night it also publishes such a package to your repository's [releases](https://github.com/XxX-Daniil-underscore-Zaikin-XxX/PapyrusDefaultProject/releases). If you have some early-stage features you'd like people to test, it's super easy to share these nightly releases.

You can read more about them [here](https://docs.github.com/en/actions)

# VSCode Papyrus Extension

This is a wonderful tool that drags Papyrus kicking and screaming into the age of modern IDEs. It's got autocomplete, error highlighting, and much more. You can even Ctrl-Click on symbols such as variables and function names to view their definitions. It's available for download in the [VSCode Extension Marketplace](https://marketplace.visualstudio.com/items?itemName=joelday.papyrus-lang-vscode).

The main purpose of this extension, besides giving you those modern IDE tools, is to completely eradicate the frustrating rigamarole of searching for script sources to compile someone else's scripts with. Currently, the most common method for doing so involves manually finding and downloading sometimes dozens of script sources before running your compiler from Mod Organizer. Quite often, the compilation error from the missing source script won't be enough for you to deduce the mod, and equally often, the mod's script sources are not easy to find.

While you can also run VSCode through Mod Organizer, Pyro gives you a better option: the `.ppj`. With a `.ppj`, you can import scripts outside Skyrim's `Data` folder for compilation. The first upside is that you can compile scripts without the Mod Organizer. The second is that you can leverage the VSCode Extension's incredible features. The third is that your mod becomes far more accessible to other developers - with a proper setup, they can clone your repo and start coding in less than a minute.

Importing scripts already downloaded to your computer is as simple as adding their paths to `Source\Scripts\skyrimse.ppj`. But a far better way is to include [remotes](https://wiki.fireundubh.com/pyro/remotes). Pyro automatically downloads the scripts in these URLs when you compile your code, and the Extension looks at those downloads as if they were normal imports. This makes contributing to your mod quick and simple, and also allows GitHub to automatically compile your code whenever you push a commit.

# FOMODs

If you've ever been greeted with a pop-up window while installing your mod, it was likely the work of a FOMOD.

FOMODs are probably too complicated and unnecessary to discuss in this guide, but I have included a sample FOMOD you can peruse and build upon. You can also look at `build-release.yml` to see a rough process for packaging a mod in FOMOD format.

You can find out more about FOMODs [here](https://stepmodifications.org/wiki/Guide:FOMOD) and [here](https://fomod-docs.readthedocs.io/en/latest/tutorial.html). If you'd prefer a video, [this](https://www.youtube.com/watch?v=rr79YmimJW0) is a good one.

# Mutagen

You may notice a `main.csx` file in the root of this repository. It's a lightweight [`dotnet-script`](https://github.com/dotnet-script/dotnet-script) file that will allow you to leverage [Mutagen](https://github.com/Mutagen-Modding/Mutagen), a plugin editor library that's as fast as it's cool.

This will allow you to create patches for your mod programmatically, solving common problems such as being forced to manually update each `.esp` every time you make a change in a shared record. Say, for instance, that you want to make an armor mod with a patch that'll change its model; for this patch, you can make a second `.esp` with the changed `.nif`, then use [Translation Masks](https://mutagen-modding.github.io/Mutagen/plugins/Translation-Masks/) in a script that'll copy everything besides the changed `.nif` from the original armor to the patch.

I've included some sample operations in `main.csx` that should familiarize you with basic Mutagen concepts. I must emphasize that it's an incredibly powerful library - the example code doesn't even scratch the surface.

There are two caveats, however.

First, if you want to perform operations on more than just your mod, consider using [Synthesis](https://github.com/mutagen-modding/Synthesis) instead. It's a purpose-built tool, and its purpose is to use Mutagen on entire load orders. In every case I can think of, it would serve you better than finding workarounds to access the other mods from the script.

Second, you must construct your script so that running it several times will produce the same effect as running it once; this is because I've set VSCode up to automatically run this script whenever you Serialize your `.esp`.

I'll give an example: say you've written an armor mod, and you've decided to put your name at the end of each armor's `EditorID`. You may choose to accomplish this by looping through each armor in `MyCoolArmorMod.esp`, doing something like `armor.EditorID += "MyName`, then writing to `MyCoolArmorMod.esp`. This would be a mistake - every time the script is run, all armors would get a `MyName`, so quite quickly, you will find that `MyCoolArmorMod.esp` is filled with armors like `MyCoolArmorMyNameMyNameMyNameMyName`. A more correct way of writing the script would be to check if the armor already has `MyName` appended, e.g. by `armor.EditorID.Contains(MyName)` or `Regex.Matches(armor.EditorID, "MyName$")`, before appending `MyName`.