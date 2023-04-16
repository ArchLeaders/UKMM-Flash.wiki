# What is UKMM Flash?

UKMM Flash is a mod processing tool designed to make mod development quick and easy.<br>
It uses [U-King Mod Manager](https://github.com/NiceneNerd/ukmm) by [Nicene Nerd](https://github.com/NiceneNerd/) behind the scenes to quickly process the mod files with limited user interactions.

> *[Setup >](https://github.com/ArchLeaders/UKMM-Flash/wiki/Setup)*

## Features

As well as basic mod creation options, UKMM Flash comes with a few special features to help speed up the modding workflow.

### Compile and decompile rules

When developing with UKMM Flash, you can add compiler rules to your mod, which will construct the logic for the Compile and Decompile actions on the left panel.

Each compiler rule has a pattern and action. The pattern is a wild-card search pattern that's used to define which files the action will apply to. With that, you'll select an action to use on each file found by the search pattern. Currently only a few actions are implemented, but it should be enough to get you started. The actions are as follows:

- **Aamp to Yaml**<br>
  This action will convert each found file to YAML, and then back to AAMP when the `Compile` action runs. (The files are assumed to be AAMP - sYaz0 compression is handled automatically)

- **Byml to Yaml**<br>
  This action will convert each found file to YAML, and then back to BYML when the `Compile` action runs. (The files are assumed to be BYML - sYaz0 compression is handled automatically)

- **Sarc to Folder**<br>
  This action will extract each found archive to a folder, and then back to an archive when the `Compile` action runs. (The files are assumed to be SARC - sYaz0 compression is handled automatically)

More actions can be added in future, if you have any ideas, please make a [feature request]().

### Package

When you are ready to publish your mod, you can use this function to package your mod into a UKMM mod zip.

### Fetch files

Quickly copy files from your game dump into your mod folder. This function will also except a wild-card pattern for fetching multiple files.

> *e.g. `**/MainField/**/A-2_*.smubin`<br>*
> ```
> 0010\Map\MainField\A-2\A-2_Dynamic.smubin
> 0010\Map\MainField\A-2\A-2_Static.smubin
> ```