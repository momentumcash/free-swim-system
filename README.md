# FREE Advanced Swim System (Roblox)

Real swimming for your Roblox game. Drag it in, set it up in 2 minutes.

System by **@skaterstudios**. Shared free by **@momentumcash**. Free to use in your games, no credit needed.

▶ **[Watch the video](pics/trailer.mp4)**

![Swim System](pics/cover.jpg)

## What you get

- Smooth swim physics + custom swim animations
- Breathing + drowning bar
- Spin move (double tap jump / space)
- Dive in, swim up, jump out
- Underwater camera, fog, bubbles, sound + trails
- Any part tagged `Water` turns into real water

| ![Breathing](pics/breathing.jpg) | ![Surface](pics/surface.jpg) |
|---|---|
| ![Spin](pics/spin.jpg) | ![Drowning](pics/drowning.jpg) |

## Set it up with your AI (easiest)

Connect Roblox Studio to Claude Code first: in Studio, **Assistant** > **...** > **Manage MCP Servers** > **Quick connect** > **Claude Code**. Open your game in Studio, then paste this into Claude Code:

```
Set up the FREE Swim System from https://github.com/momentumcash/free-swim-system in my open Roblox Studio game.
Download "FREE Swim System.rbxm", insert it, and move each folder's contents into the matching service
(ReplicatedStorage, ServerScriptService, ServerStorage, Workspace).
Then tell me exactly how to publish the 3 animations in Workspace > Swimming Animations > AnimSaves
and put my new IDs into ReplicatedStorage/SwimSystem/Shared/AssetIDs.
Finally add a big part tagged "Water" and press Play to check I can swim.
```

## Or set it up yourself

1. Download **`FREE Swim System.rbxm`** (click it > **Download raw file**).
2. Drag it into Roblox Studio.
3. Open the folder and drag each folder's contents into the matching service: ReplicatedStorage → ReplicatedStorage, ServerScriptService → ServerScriptService, and the same for ServerStorage and Workspace.
4. Publish the 3 animations: Workspace > Swimming Animations > right-click **AnimSaves** > open in the Animation Editor > publish **Swim Idle**, **Swimming Forward** and **Dive**.
5. Paste your 3 new IDs into `ReplicatedStorage/SwimSystem/Shared/AssetIDs`.
6. Put a part where you want water > tag it `Water` > press **Play**.

> Skip steps 4-5 and your character won't animate. Roblox only plays animations you own.

**Tweak it:** speed, breath and camera settings live in `ReplicatedStorage/SwimSystem/Shared/` (`Configuration`, `BreathConfiguration`, `CameraConfiguration`).

## Licence

Made by [@skaterstudios](https://skaterstudios.com). Free to use in your games, no credit needed. Never sell this system or put it behind a paywall.
