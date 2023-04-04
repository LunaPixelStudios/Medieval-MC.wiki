**There are a lot of factors that can cause performance issues in your game, the most notably is that you have not set enough RAM for the Modpack. Below is a guide to help you get the best performance out of the Modpack as possible!**

---------------------------------------------------------------------------------------------------------------------------------------------------------

### **RAM Allocation and Java Installation**
**This should fix most of your Performance Issues**

There are quite a few Java distributions, none of which are better than [Eclipse Adoptium/Temurin](https://adoptium.net/temurin/releases/). We recommend uninstalling any OTHER versions of java that you have installed, and installing a Temurin build. Different versions of MC require a different version of Java:
- 1.16.5 requires Java 11 (or Java 8 as a fallback)
- 1.18.2+ requires Java 18 (or Java 17 as a fallback)

Note: When installing temurin, PLEASE MAKE SURE that you select Add to PATH, otherwise you WILL NEED to mess with system path variables. This depends on your OS, and if this is the case please look up a guide on how to change java versions in your path

We also recommend increasing the amount of RAM Minecraft has. Minecraft is a very memory hungry application, and mods make it even more so.

**(If you already know how much RAM your PC has, you can skip 1-3)**

1) Open Task Manager (Ctrl + Shift + Escape)
2) Go to the Performance tab at the top
3) Find the number under Memory (For example 5.8/7.9GB means your device has 8GB. 7.4/15.9GB means you have 16GB)

**If you have 12GB or more, allocate 8000MB of RAM to Minecraft.
If you have 8GB, allocate between 5000MB and 5500MB of RAM to Minecraft.**

To allocate ram on CurseForge, use this tutorial: https://www.youtube.com/watch?v=P3hd9MKWvXw&t=130s
For other launchers, a Google/YouTube search should help, or you can ask here.

_IF you want to allocate more than 8000MB then we recommend not allocating more than 12000MB_

---------------------------------------------------------------------------------------------------------------------------------------------------------

### **Launchers**
We don't recommend the use of CurseForge launcher. This is due to the fact that historically, many users have had trouble with CurseForge incorrectly installing the modpack, causing bugs and unintended behaviour, and breaking not only the modpacks but the launcher itself (if you want to see evidence of this, please take a look at the announcements channel in LPS discord). CurseForge also bundles itself with Overwolf, a bloatware program that uses up a lot of performance on your PC, which can inadvertently affect Minecraft's performance as well.

To remedy this, we recommend users switch to either ATLauncher GDLauncher. Both launchers have proven to be more reliable, with ATLauncher being the most reliable launcher. Both have significantly better reliability and overall better performance when running our modpacks.

You can download ATLauncher from here: https://atlauncher.com/downloads 

You can download GDLauncher from here: https://gdlauncher.com/en/download/


---------------------------------------------------------------------------------------------------------------------------------------------------------

### **EXTRA**

**If you are still experiencing lag**

Press F3, in game in a world, on your keyboard and check the percentage next to "Memory:". If it shows your game is using most of the RAM you've allocated, feel free to allocate more (With a max or 12GB Allocated). Try not adding too much, as Minecraft can sometimes perform worse with too much ram. Also, make sure you leave 2-3 GB for Windows to run - otherwise your game performance will decrease.

**Tweak some video settings**

There's a few settings you can change that should overall not affect the modpack in any way, while also improving FPS.

- **Render Distance**: _Bump this down to 8 or even lower if you need to_. Do note this will reduce the overall amount of blocks and entities you can see, so try to experiment with it and find a tradeoff.
- **Simulation Distance**: _Always recommended to push down to the lowest value_. This reduces the overall chunks around you that tick (update for things like crop growth, redstone, mobs, etc), but its still large enough that you probably won't notice it. If you do notice some things stop working, first try and see if you can force-load those chunks before reverting.
- **Particles to Decreased**: Fairly straightforward. Decreased will NOT remove any particles, it will simply reduce the amount rendered. This can often improve performance heavily, especially in areas with a lot of particle effects.
- **Entity Distance**: The default at 100% renders entities up to 10 chunks away. Most players don't often need to see mobs from so far away, so _you can safely turn this down to either 75% or even 50%_.
- **Performance - Increase chunk update threads to 3-4**: This can massively help improve chunk generation times especially when moving fast. Your world should no longer freeze up when trying to generate chunks while you are flying really fast, for example.

**Close Programs**

If your Memory is at high usage and Discord, Google, Overwolf, Curseforge, or other programs which are using lots of memory are open, close them via task manager (Press CTRL + Shift + Escape.) Just be sure not to close anything essential for your computer to run. 

**Extra 1.16.5 Modpacks Performance Guide**

If you are playing a 1.16.5 Modpack, you can uninstall Java 8 and install Java 11 from here https://adoptium.net/temurin/releases/?version=11. Install & run the .ms1 file if you are on Windows. Adoptium releases of Java are much more optimized and have no known memory leaks. The same applies for 1.18.2 and 1.19.2, except you will need Java 18 instead.

**Other**

Setting Minecraft to high priority can result in minor FPS improvements. A tutorial can be found here https://www.youtube.com/watch?v=j1Rtd8JiClA 

Disabling Hardware-accelerated GPU scheduling reduces latency and stuttering and increases FPS across all games. To do this, press the Windows button and search Graphics Settings. On Windows 10, simply turn the switch off. Windows 11 requires a few extra steps - click the blue text.

---------------------------------------------------------------------------------------------------------------------------------------------------------

**Better Minecraft Plus requires 8 GB or there will be, at best, minor lag.**

Some additional things you can do to increase FPS, but can cause unwanted side effects. These should be last resort:
1) Remove the Dynamic Lights mod. If you are playing Fabric, this is called LambDynamicLights. On Forge, it is called Magnesium & Rubidium Dynamic Lights.
2) Remove the Simple Discord Rich Presence mod (goes by several names). You can also remove the Bisect Hosting Menu mod. Removing these mods are very unlikely to improve your FPS but, as I said, these are last resort options.
3) Removing Illuminations can increase your FPS considerably.
4) Removing Dynamic Surroundings, Ambient Sounds 5, and Presence Footsteps will remove a lot of the ambience from gameplay, but may increase FPS substantially.
5) Fabric only - Removing Nicer Skies and Sound Physics Remastered can slightly increase FPS.
6) This will only work on Forge versions.
Press escape ingame, click Mods, search Forge, click forge-client, and enable Force Threaded Chunk Rendering. This can result in worse FPS or much higher FPS, so it's best to check your FPS before and after.