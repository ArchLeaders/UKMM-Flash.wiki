## Prerequisites

- .NET 7.0 Runtime - *[Windows](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-7.0.5-windows-x64-installer), [Linux](https://learn.microsoft.com/dotnet/core/install/linux?WT.mc_id=dotnet-35129-website)*
- Legally dumped copy of **Breath of the Wild** - *[Guide](https://zeldamods.org/wiki/Help:Dumping_games)*
- The latest release of [U-King Mod Manager](https://github.com/NiceneNerd/ukmm/releases/latest)
- The latest release of [UKMM-Flash](https://github.com/ArchLeaders/UKMM-Flash/releases/latest)

### Installing the .NET runtime

> For linux users, please follow the [guide](https://learn.microsoft.com/dotnet/core/install/linux?WT.mc_id=dotnet-35129-website) provided by Microsoft.

1. Download the installer using the link above.
2. Run the executable as administrator, click `Install` on the setup wizard and wait for completion.
3. If required, restart your PC.

### Installing U-King Mod Manager

1. Download UKMM using the link provided above.
2. Extract the downloaded zip to a location of your choice. (Note the location, as you'll need it later)

## UKMM Flash - First Time Setup

1. Download the latest release of UKMM-Flash using the link above.
2. Move the exe to a [convenient location](#optional-add-ukmm-flash-to-path)
3. Run the executable and click the button labelled `Settings` in the bottom left.
4. Fill in each field as follows:
   - **UKMM Path**<br>
     This is the absolute path to the `ukmm` executable downloaded previously.
   - **Mods Path**<br>
     This is the default path used for creating new mods.
   - **Game Path**<br>
     This is the absolute path to your WiiU game dump (only required if the Switch paths are not set)
   - **Update Path**<br>
     This is the absolute path to your WiiU update (v208) dump (only required if the Switch paths are not set)
   - **DLC Path**<br>
     This is the absolute path to your WiiU DLC dump (only required if the Switch paths are not set)
   - **Game Path NX**<br>
     This is the absolute path to your Switch Game & Update dump (only required if the WiiU paths are not set)
   - **UKMM Path**<br>
     This is the absolute path to your Switch DLC dump (only required if the WiiU paths are not set)


## [Optional] Add UKMM Flash to PATH

For extra convenience, you can add UKMM-Flash to the system environment variable `PATH`. This will allow you to initialize UKMM-Flash from file explorer in the current folder.

1. Open `Edit the system environment variables` (Control Panel).<br><br>
   <img height="160" src="https://user-images.githubusercontent.com/80713508/232269739-5db234c2-24df-4488-80e4-fbe174cc1a55.png">
2. Click `Environment Variables` in the lower right corner of the _system properties_ form.
3. In either the _user variables_ or _system variables_, search for the entry named `Path`.
4. Click `Edit`, then in the new form, click `New` and paste in the directory containing the `UkmmFlash.exe` executable.
5. Click `Ok` on all the underlying forms to save the changes.

If you were successful, you should now be able to type `UkmmFlash.exe` (or your own exe name) into the file explorer cookie bar to open UKMM-Flash in that folder.

<img height="260" src="https://user-images.githubusercontent.com/80713508/232271473-f3088485-2242-49e2-b940-4997f4987115.png">

