CodeXL is AMD's GPU debugging suite. Although it is geared for AMD it will run on nVidia or Intel GPUs however some of the functionality will not work (like shader debugging). You can grab the latest version from [github](https://github.com/GPUOpen-Tools/CodeXL/releases).

In order to run it with SoA you will need to create a project for it. First select "Create a new project for debugging" as shown below. 

![create project](https://github.com/caseymcc/SoACode-Public/raw/codexl/docs/codexl/create.png)

Next fill out the Project settings, at the moment you will only need to fill out the "General" tab. 

![settings](https://github.com/caseymcc/SoACode-Public/raw/codexl/docs/codexl/settings.png)

1. Give the project a name "SoA" works. 
2. Set the "Executable Path:" - this will be the path to exe built by the compiler. It will be in the repo folder under the directory "build/Soa/Debug/soa.exe" if you used the build.bat/sh files, otherwise it will be under the directory you gave to cmake under "Soa/Debug/soa.exe". 
3. Set the "Working Directory" to the game Submodule folder, this should be at the repo root directory.
4. Set "Command Line Arguments", this will just be "-a"
5. Set the "Source Files Directories:", choose the "..." but and add the "SoA" folder and the "Vorb/src" at the root of the repo directory.

![source](https://github.com/caseymcc/SoACode-Public/raw/codexl/docs/codexl/source.png)