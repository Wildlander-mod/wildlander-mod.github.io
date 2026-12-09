---
layout: default
title: How Do I Update?
nav_exclude: true
# Copy of HowDoI/How-to-update.md so the old link wiki.wildlandermod.com/09-How-Do-i/How-to-update/ (from a site we do not control) works. Hidden from the nav; keep the two pages in step.
has_toc: false
has_children: false
nav_order: 2

description: How Do I Update?
---

## Before proceeding 

1. Make sure that Mod Organizer is closed.
1. Skyrim is closed.
1. Wabbajack is closed.
1. launcher is closed.

-----

{: .warning } 
> **We recommend that everyone performs a clean install every time they upgrade.**  
>
> The reason for this is Wabbajack reads though and CRC checks everything in the mods folder. Unfortunately this process takes a long time to do, and doesn't detect corrupted files 100% of the time.

## Clean Install of Mods (optional, but recommended) 

Perform a clean install - Delete your Game-files\Mods folder before continuing (the folder circled in the example below).**  

The reason for this is Wabbajack reads through and CRC checks everything in the mods folder. Unfortunately this process takes a long time to do, and can't detect corrupted files 100% of the time.

![image](https://user-images.githubusercontent.com/26418143/194085051-7e3ffb22-3a21-44e6-8e5d-c4ffa587ac53.png)

---

## Update Process

1) Open Wabbajack and wait for it to update. (This maybe called step 1 - Wabbajack.exe)

![image](https://user-images.githubusercontent.com/26418143/174670288-a42427ec-b2ee-45b2-8f9a-542911cfb7dd.png)

2) From Wabbajack interface click Browse Modlists

![image](https://user-images.githubusercontent.com/26418143/174670437-886dc886-31bf-4d10-9ffd-5200fb997d53.png)

3) From drop-down select "Skyrim Special edition" and in search type "wild". then click the download Icon

![image](https://user-images.githubusercontent.com/26418143/174670620-ea744f26-fdea-4e9a-bc9b-0e7f88a1bc09.png)

4) Select the same folders you did for your original install. Tick Overwrite install. Then hit the blue Play button

![image](https://user-images.githubusercontent.com/26418143/174670914-ff9e0778-2570-4cca-9e6a-2004158d04ec.png)

5) Wait for installation to complete - Manual Install users you will be clicking download again for the additional mods.

6) Open your launcher and click launch.

---
## Issues after a Update

### My Game Crashes/Doesn't start.

1. Make sure any 3rd party anti-virus is turned off.
1. Delete **everything** from the Game files folder with the exception to Downloads.
1. Re-do The Update process.
1. Check the game starts

---

### It's telling me SKSE can't be downloaded

You are trying to reinstall Wildlander 1.0 from the .Wabbajack file. Please Delete the .Wabbajack file, run Wabbajack Installer.exe and download the latest from the gallery.

---

### Help! My face is missing.

If you load into the game after updating and your face is missing, please 
     
Open the developer console with tilde (~)
     
Type showracemenu, and hit Enter
     
In the character creation, set your Face part to 1

![image](https://user-images.githubusercontent.com/26418143/175121259-f75c6565-1bbd-441e-86a5-32cb8de011fb.png)

This should magically re-appear your missing face.