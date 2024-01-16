### Allocate more RAM
**You may not need to do this, more info [here](https://github.com/LunaPixelStudios/Better-MC/wiki/Dynamic-Resources-Notes)!**

If you don't know how much RAM your device has, read the instructions below:
1. Open Task Manager (Ctrl + Shift + Esc)
2. Open the performance tab
3. Press the memory label, your RAM amount is written in the top right (e.g. 16 GB)

Rule of thumb for allocating RAM to Minecraft:
- **Less or equal to 8 GB**: Allocate between 5 GB (5000 MB) to 5.5 GB (5500 MB)
- **Greater than 8 GB**: Allocate 8 GB (8000 MB) to 10 GB (10000 MB)

Each launcher has a slightly different way of doing it:
- AT: https://www.youtube.com/watch?v=UYYwjqBcQMQ
- CurseForge: https://www.youtube.com/watch?v=P3hd9MKWvXw&t=130s

***

### Install an optimized version of Java
**THIS WILL NOT WORK WITH CURSEFORGE LAUNCHER!**

We recommend using [Eclipse Adoptium/Temurin](https://adoptium.net/temurin/releases/) builds of Java and removing all other Java versions present on your computer. Download and run the x64 .msi file, if you are on Windows.

Depending on which version of Minecraft you are playing, the version of Java to use differs:
- **1.16.5** requires [Java 11](https://adoptium.net/temurin/releases/?version=11)
- **1.18.2+** requires [Java 18](https://adoptium.net/temurin/releases/?version=18)

If you plan on developing mods of your own at some point, install the JDK, or Java Development Kit. If you are simply a user and do not wish to develop mods, install the JRE. 

Once you have installed the optimized build of Java, you need to tell your game to use it.

On ATLauncher: Go to Settings, Java/Minecraft at the top, uncheck "Use Java Provided by Minecraft", select "Browse" next to Java Path, navigate to Program Files and find the folder named "Eclipse Adoptium". Double click "javaw.exe", **not** "java.exe". If you do not see either of these in any of the folders, just make the Browse window say "Look in jdk-xx.x.x.x.xxx-hotspot" at the top, with the x's representing numbers. An example can be seen [here](https://cdn.discordapp.com/attachments/790272038047711242/1111524122376286248/image.png).

Make sure to uncheck the "Use Java Provided by Minecraft" checkbox.

For a bigger performance boost, you can use special Java arguments - instructions for how Java should run the game. [This guide by Mukul1127](https://github.com/Mukul1127/Minecraft-Performance-Flags-Benchmarks) appears to be the most updated. If you find any issues that you can verify are happening due to the provided args, report it on [their Issues tab](https://github.com/Mukul1127/Minecraft-Performance-Flags-Benchmarks/issues)
***

### Updating GPU drivers
Updating GPU drivers will ensure you have the latest performance boosts provided by your GPU vendor.

If you don't know which GPU you have, read the instructions below:
1. Open Task Manager (Ctrl + Shift + Esc)
2. Open the performance tab
3. Press GPU 0, your GPU is written on the top right (e.g. NVIDIA GeForce GTX 1070 Ti)

*note: It is possible your pc has multiple GPUs (you will see a GPU 0 and GPU 1). usually GPU 1 will be the dedicated (aka usually better) GPU, and it will usually be from either AMD or NVIDIA.*

Driver downloads by manufacturer:
- **AMD**: https://www.amd.com/en/support, press *Download Windows Drivers*
- **Intel**: https://www.intel.com/content/www/us/en/download-center/home.html, press *Get Started* under *Automatically update..*
- **NVIDIA**: https://www.nvidia.com/Download/index.aspx?lang=en-us, when running, press Express, or if you must use Custom, make sure to select GeForce Experience


On a similar note, [this simple tweak](https://gist.github.com/KhanhPham05/30cad61653fbce7a7b79558340ee608c) can improve performance substantially.
***

### Using a reliable launcher
We recommend using ATLauncher as a reliable, effective, and performant launcher. Download the launcher from their website [here](https://atlauncher.com/downloads), follow [this guide](https://atlauncher.com/help/add-account) to add your Minecraft account to the launcher. To install our modpacks:

1. Go to the Packs tab on the right, then click "Curseforge" on the left.
2. Search the modpack you wish to download.
3. Click "New Instance". Click "Ok" on the opted out mods warning, then click "Open All" on the manual download screen.
4. Let the mods download, ATLauncher will grab them from your Downloads folder and automatically add them to the modpack.
5. Go to the Instances tab, and click "Play" on the modpack you downloaded. If you ever see an "Update" button on the instance, click it.

***

### Extra Tips
#### Using Java 18 on 1.16.5
*note: This may cause issues, though it is unlikely*

Add the following [java arguments](https://github.com/embeddedt/ModernFix/wiki/1.16---required-arguments-for-Java-17) (courtesy of embeddedt) to your launcher, and switch your profile to use Java 18.

#### Tweaking video settings
- **Render Distance:** You see less but the tradeoff is higher FPS.
- **Simulation Distance:** Reduce to lowest value (may break farms, forceload relevant chunks)
- **Particles:** Decreased or Minimal (may not show some particles)
- **Entity Distance:** Reduce to 75% at the minimum (too low won't render fireballs from ghasts/blazes until its too late)

#### Modifying mod configurations
ModernFix (config located at `config/modernfix-mixins.properties`):
- `mixin.perf.dynamic_resources=true`: reduces RAM usage, may cause visual glitches (all of our 1.20+ packs have this enabled by default)
- `mixin.perf.deduplicate_location=true`: may cause longer load times, but reduces ram usage
- `mixin.perf.faster_item_rendering=true`: triples your FPS when your inventory is open, but may cause minor visual glitches
If you encounter any issues caused by these config options, please report them [here](https://github.com/embeddedt/ModernFix/issues)

## FOV Scale
The following only applies to 1.19.2 & 1.20.1 Fabric and Forge:
1. Install the latest version of BadOptimizations [here](https://modrinth.com/mod/badoptimizations/versions). Make sure the version you download is for the same modloader and Minecraft version that the modpack is on. For example, BMC1 Fabric users would install the 1.19.2 Fabric version of the mod.
2. Navigate to the mods folder. Most launchers have a [Open Folder](https://github.com/LunaPixelStudios/Better-MC/assets/112908845/cab62c68-6acd-4009-83d9-478f2616b42c) option for easy access. 
Alternatively, you can launch the game, go to the "Resourcepacks" tab in Options and then click "Open Resourcepacks Folder". Go to the main modpack directory from there, and then find the "mods folder".
3. Drag the jar file you installed from Step 1 into the mods folder. Make sure to delete the previous version of BadOptimizations, if another version was present.
4. Relaunch the game, and navigate to Options again. Here, you can set your FOV Scale to 0%. The BadOptimizations mod will prevent any FOV calculations from happening with this setting set to 0%, which should give a performance boost.

## Disabling the FPS Counter

By installing the BadOptimizations mod (as detailed under the "FOV Scale" section), following these instructions will improve FPS even more.

The way that Minecraft renders text is *very* inefficient. Having the ingame FPS counter enabled, or having the F3 debug menu open will decrease FPS by a lot. While we do use mods that help speed up text rendering, these mods can only do so much to help.
Keeping any form of ingame FPS counter disabled will improve FPS. You can use external tools like [FrameView](https://www.nvidia.com/en-us/geforce/technologies/frameview/) to measure FPS in a more efficient way.

#### Changing Windows settings
- Enable hardware-accelerated GPU scheduling, details can be found [here](https://www.technewstoday.com/hardware-accelerated-gpu-scheduling-on-or-off/). Note that this can make games run worse for some people, so do a benchmark before & after enabling.
- Set process priority to high, a tutorial for making it permanent can be found [here](https://www.youtube.com/watch?v=j1Rtd8JiClA)
- Disable unnecessary startup apps from task manager:
  - Open Task Manager (Ctrl + Shift + Esc)
  - Navigate to Startup apps
  - Disable anything non-essential (this does not delete the program, it just prevents it from using system resources)

## Using Lossless Scaling (Paid Software)
As an extra, mainly if playing with shaders, you can purchase the [Lossless Scaling app on Steam](https://store.steampowered.com/app/993090/Lossless_Scaling/).

Lossless Scaling is a simple yet powerful tool that allows you to upscale any game, including Minecraft. But its best feature is the new **Frame Generation** option, similar to FSR3's and DLSS3 FG, without the need of a RTX 4000 card or a 7XXX series AMD card.

By just using Frame Generation you can potentially double your FPS, the only requirement is that you can get half of your refresh rate as stable FPS. If you have 60hz, you should have stable 30 fps at all times, 72 fps in the case of 144hz, etc.

The downsides of Frame Generation is that you might notice slight input lag, which is mostly noticeable in lower end PCs, and small artifacts may appear when moving your camera rapidly, but it is not game breaking and from our tests it is definetly worth it for its price; as it's only 5 USD.

### How to set up Frame Generation with Lossless Scaling
1. Enter the app's settings and select a hotkey

![Choosing a hotkey](https://cdn.discordapp.com/attachments/1050578253489917992/1196719628165054484/image.png)


2. Enable "LSFG" under Frame Generation

![Enabling frame gen](https://cdn.discordapp.com/attachments/1050578253489917992/1196719899909824582/image.png)


3. Get in game and limit your FPS to half of your refresh rate (30 if 60hz, 72 if 144hz, 83 if 165hz, etc). Make sure VSync is also disabled.


4. Press the hotkey assigned to lossless scaling with the game windowed, it will get in fullscreen after it is enabled.


5. Frame Generation is enabled!