This guide will cover the basic setup of a mod and explain some of the finer details to note when using this versus the conventional mod development setup.

## Create the mod folder

To create a new mod folder, simply open UKMM-Flash and click `Create Mod`. This will create a new mod folder in the *mods path* defined in the settings.

#### Folder Structure

To keep development files (e.g. png textures, blender projects, etc) apart from mod files (sbfres models, sarc archives, etc), UKMM-Flash uses a `build` folder to store *just* the mod files. This way development files will stay in the mod folder, but the mod will only be deployed with the fully constructed mod files.

**Example:**

```
my-mod/
├── assets/
│   ├── MyMod-Model.blend
│   └── textures/
│       ├── MyModTexture_Alb.png
│       ├── MyModTexture_Nrm.png
│       └── MyModTexture_Spm.png
├── build/
│   ├── aoc/
│   │   └── 0010/
│   │       └── Map/
│   │           └── MainField/
│   │               └── A-2/
│   │                   └── A-2_Dynamic.smubin
│   └── content/
│       └── Model/
│           ├── MyModModel.sbfres
│           ├── MyModModel.Tex1.sbfres
│           └── MyModModel.Tex2.sbfres
└── scripts/
    └── generate_map_files.py
```

***Note: UKMM-Flash will always assume a `build` folder exists, make sure your mod is formatted correctly before using UKMM-Flash.***

## UKMM Profile (Temporary Workaround)

As a temporary workaround, it's required to create a new profile in UKMM before deploying your mod with UKMM-Flash. The profile name must match the mod name exactly. The name will be the mod folder name, which is also displayed in the UKMM-Flash user interface.

---

*Work in progress...*