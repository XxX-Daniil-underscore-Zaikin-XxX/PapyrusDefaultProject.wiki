I'll assume that some people may not be familiar with coding, so I tailored this guide as such.

> [!TIP]
> If you need help with any of the instructions here, Google is your best friend. It can take you surprisingly far. Alternatively, you can [make a new issue](https://github.com/XxX-Daniil-underscore-Zaikin-XxX/PapyrusDefaultProject/issues/new).

# VSCode

The first thing you'll need is a text editor for your project. VSCode is what I prefer for Papyrus, and many features of this project will only work in VSCode. If you'd like to learn more, check [this](https://code.visualstudio.com/docs) out.

## Installation

You can download an installer from the [official website](https://code.visualstudio.com/download).

## Extensions

To make the most of VSCode, I'd recommend adding the following extensions:
 - GitHub Actions
 - GitLens
 - IntelliCode
 - Papyrus
 - C#

Don't be put off by GitLens's warnings about premium features - if your `git` repository is public, you can use everything for free.

# git

The second thing you need is `git`.

## Why git?

`git` is a version control system - in other words, it tracks the changes you and others make to a project. It greatly speeds up development by providing a safety net (by letting developers quickly roll back to a working version of their project) and allowing for structured and consistent collaboration (through branches and the Pull Request system). You can read more about it [here](https://www.atlassian.com/git/tutorials/what-is-git) and [here](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F).

## Installation

Follow the guide [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to install it.

# Spriggit

Spriggit is a tool for converting Bethesda plugins (e.g. `.esp` files) into human-readable `.yaml`s or `.json`s. Since I have chosen `.yaml` for this project, I'll refer to the Spriggit-generated files as such going forward.

## Why Spriggit?

In the Spriggit lingo, you *serialize* a plugin when you convert it from `.esp` to `.yaml`. You *deserialize* it when you convert it from `.yaml` to `.esp`.

The primary purpose of serializing a plugin isn't to make it human-readable; instead, what we're after is `git`. Because Bethesda plugins are compressed, `git` cannot properly track their changes. This makes it an absolute pain for multiple people to work on one project, and it becomes exceptionally difficult to keep an account of changes in the mod. When that plugin is serialized, `git` can track its changes and be used properly.

## Installation

From the [latest releases](https://github.com/Mutagen-Modding/Spriggit/releases), download `SpriggitCLI.zip` and extract it to any folder not in `Program Files` or `Program Files (x86)`. Make sure to remember this location for later.

# Caprica

Caprica is a blazing-fast open-source Papyrus compiler. You can read more about it [here](https://github.com/Orvid/Caprica).

Do note that the Language Extensions are disabled for this project until support for them is added in the VSCode Papyrus extension.

## Installation

The best place to install Caprica from is [here](https://github.com/Orvid/Caprica/actions/runs/9566782007/artifacts/1613167444). Extract it to any folder not in `Program Files` and remember that location for later.

# Pyro

Pyro is an incremental build tool for Papyrus. In layman's terms, it lets the compiler save time by only compiling the files with recent changes. You can start [here](https://github.com/fireundubh/pyro) to learn more about Pyro.

## Installation

This will be more involved than the other installations. The Papyrus extension for VSCode already has a bundled Pyro installation, but it's an older version that doesn't quite work with Caprica. It must be replaced.

First, download [this](https://github.com/XxX-Daniil-underscore-Zaikin-XxX/pyro/actions/runs/10465455857/artifacts/1830685822) version of Pyro.

Next, open your VSCode extension storage. You'll usually find it under `Users\\YourUsername\\.vscode\\extensions` (e.g. `C:\\Users\\YourUsername\\.vscode\extensions\\`)

Inside it, open `joelday.papyrus-lang-vscode-3.2.0` (or something very similar - the numbers at the end may be different) and replace the contents of the `pyro` folder with what you just downloaded.

There is one final step. To download from GitHub, you must first create a [GitHub access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens). Then, find your Pyro installation within the Extension (where you previously installed it), and create a new file called `.secrets` without an extension. Fill it in as per the instructions [here](https://wiki.fireundubh.com/pyro/remotes).

# dotnet-script

[dotnet-script](https://github.com/dotnet-script/dotnet-script) allows running C# code without the baggage of Solutions.

## Why dotnet-script?

Noggog's [Mutagen](https://github.com/Mutagen-Modding/Mutagen) is an extremely powerful library, and `dotnet-script` is a lightweight way to access that library. When used properly, it will save you an incredible amount of time.

## Installation

Follow the installation instructions on its [home page](https://github.com/dotnet-script/dotnet-script). Make sure you install all its requirements as well.