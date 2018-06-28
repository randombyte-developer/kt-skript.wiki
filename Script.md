All scripts in the `scripts` folder all loaded by default. The `ID` of each script is its filename without the `.ktskript` extension. All `ID` have to be unique, no two scripts are allowed to have the same name.

The script is executed once it was loaded by the KtSkript plugin. If a script is newly loaded, which is outside the `scripts` folder, the loading script has to execute the loaded one itself.

All scripts are written in [Kotlin](https://kotlinlang.org/). You can edit them with [Notepad++](https://notepad-plus-plus.org/) or any other text editor of your choice.