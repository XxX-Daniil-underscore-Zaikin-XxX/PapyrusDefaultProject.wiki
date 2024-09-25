> [!IMPORTANT]
> Before you start, you must first install all the [Tools and Dependencies](https://github.com/XxX-Daniil-underscore-Zaikin-XxX/PapyrusDefaultProject/wiki/Tools-and-Dependencies)

## Initialise your repository

I would highly recommend clicking `Use this template` in GitHub and [cloning](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) it into a local folder.

When all is said and done, you should have a fork of my template repository under your GitHub account and a copy on your local computer.

Open it in VSCode. Check the Source Control tab to ensure you've initialized the repository (you can also run the command `git branch` on a terminal in the same directory), then go into the Papyrus tab. Ensure it's functional by descending the Skyrim SE/AE dropdowns until you find `HelloModQuestScript`.

## Delete sample project

Delete the `HelloWorldMod` and `HelloWorldModPatch` folders and `Source\Scripts\HelloModQuestScript.psc`. Make sure `Source\Scripts\skyrimse.ppj` remains!

## Prepare VSCode

Change your default shell to Git Bash. You can find the instructions [here](https://stackoverflow.com/questions/44435697/change-the-default-terminal-in-visual-studio-code).

## Add secrets

This step is extremely important, so I will repeat it here.

To download from GitHub, you must first create a [GitHub access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens). Then, find your Pyro installation within the Extension (where you previously installed it), and create a new file called `.secrets` without an extension. Fill it in as per the instructions [here](https://wiki.fireundubh.com/pyro/remotes).

## Change constants

Before you begin, you must tell this project where to find all the tools you downloaded and what it should call itself.

Change the constants in `.vscode\settings.json` as per the comments. The `NAME`s can be anything, but the `PATH`s must point to where you installed the corresponding tools.

Your next stop is `Source\Scripts\skyrimse.ppj`. Change the `Variables` as per the comments. If you use a mod manager other than Mod Organizer 2, set `modspath` to point to that mod manager's modlist instead. If (i.e. when) your scripts pull from other script sources, add them to the `.ppj` in the same format as the comment between `<Import>.</Import>` and `<Import>@gamepath\Data\Scripts\Source</Import>`. Remember that scripts lower on the list get overwritten by those higher.

Whenever possible, use [remote imports](https://wiki.fireundubh.com/pyro/remotes). If you can't find a repository that has the code of a mod you want to use, publish it yourself.

You can find more constants in `.github\workflows\build-release.yml`. Under `env`, change `ESP_NAMES` to mirror `settings.json` (although formatted differently) and `PROJECT_NAME` to something similar to `settings.json` but without spaces. Also change `GAME` to the name of the game you're developing your mod for, taken directly from its folder name. In Skyrim's case, it'll be `Skyrim Special Edition`.

The `PROJECT_NAME` from `settings.json` should also go into `moduleName` in `FOMOD Files\fomod\ModuleConfig.xml` and `Name` in `FOMOD Files\fomod\info.xml`. As for the rest of `info.xml`, you can fill it in with whatever strikes your fancy.

## Update README

Open `README.md` in your preferred text editor (you can even do this in GitHub itself) and replace it with a description of your mod. To refer back to this guide after you've deleted the `README`, go [here](https://github.com/XxX-Daniil-underscore-Zaikin-XxX/PapyrusDefaultProject/blob/main/README.md).

## Enable GitHub Actions

You can do this by going to the Actions tab in GitHub and clicking Enable. Then, go to the Build Release action and enable it as well.

## (Optional) Disable Mutagen scripts

If your plugin won't benefit from Mutagen scripts — or you just want to stop them from running automatically — you should go into `tasks.json` and remove `Run Mutagen Scripts` from the `Lint ESP` task's `dependsOn`. If you won't need them later, delete `main.csx` and `omnisharp.csx`.

## Edit .gitignore

I suggest editing the .gitignore file to keep as much sensitive information (which unfortunately includes your installation paths) away from prying eyes as possible.

All you have to do to fix this is add `settings.json` on a new line.

And that's it! You're ready to start working on your mod.

### Update git for new .gitignore

Git will continue to track updates in the files you've gitignored till you sternly tell it to back off. You can do this by opening the VSCode Git Bash terminal and using the command `git rm -r --cached .` (do not omit the dot at the end!).