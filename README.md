# TaCZ 1.21.1 NeoForge — Chill Survival & Potato ThinkPad High-FPS Pack

All mods are verified for **Minecraft 1.21.1 (NeoForge)** and placed in `mods/`.

## How to Use (PrismLauncher)
1. Create a new **1.21.1** instance with **NeoForge** in PrismLauncher.
2. Copy the `mods/` folder and `options.txt` into the instance's `.minecraft/` directory.
3. **Recommended ThinkPad JVM settings:**
   - **Java:** Java 21
   - **Memory:** `3072 MB`–`4096 MB` Xmx (4 GB is plenty thanks to FerriteCore + ModernFix; avoid over-allocating on an 8 GB ThinkPad)
   - **JVM Arguments:**
     ```
     -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1
     ```

## Included Mods (29 JARs)

### Core
- **Timeless and Classics Zero (TaCZ)** (`tacz-neoforge-1.21.1-1.2.0-hotfix2.jar`) — Includes the Sodium `0.8.14+` compatibility fix.

### High-FPS / Potato ThinkPad Performance
- **Sodium** (`sodium-neoforge-0.8.15+mc1.21.1.jar`) — Modern rendering engine for massive FPS gains.
- **Reese's Sodium Options** (`reeses-sodium-options-neoforge-2.2.9+mc1.21.1.jar`) — Cleaner video settings UI.
- **Sodium Extra** (`sodium-extra-neoforge-0.9.7+mc1.21.1.jar`) — Extra toggles for animations, particles, fog, and FPS overlay.
- **Lithium** (`lithium-neoforge-0.15.4+mc1.21.1.jar`) — Server/singleplayer tick, AI, and physics optimization.
- **FerriteCore** (`ferritecore-7.0.3-neoforge.jar`) — Cuts RAM usage significantly.
- **ModernFix** (`modernfix-neoforge-5.29.1+mc1.21.1.jar`) — Faster startup, lower memory footprint, leak fixes.
- **EntityCulling** (`entityculling-neoforge-1.12.3-mc1.21.1.jar`) — Skips rendering mobs/tile entities hidden behind walls.
- **ImmediatelyFast** (`ImmediatelyFast-NeoForge-1.6.15+1.21.1.jar`) — Speeds up HUD, text, and immediate-mode rendering (great for Intel iGPUs).
- **BadOptimizations** (`BadOptimizations-3.0.1-1.20.6-1.21.8.jar`) — Lightmap, sky, and micro-optimizations.
- **Noisium** (`noisium-neoforge-2.3.0+mc1.21-1.21.1.jar`) — Faster worldgen chunk noise (reduces stutter when exploring).
- **ScalableLux** (`ScalableLux-neoforge-0.3.0-alpha.0.8-all.jar`) — Fast multithreaded lighting engine.
- **Dynamic FPS** (`dynamic-fps-3.11.4+minecraft-1.21.0-neoforge.jar`) — Drops FPS/fan noise when alt-tabbed.

### Chill Survival & QoL
- **Farmer's Delight** (`FarmersDelight-1.21.1-1.3.4.jar`) — Cozy cooking, farming, and food progression.
- **Sophisticated Backpacks** (`sophisticatedbackpacks-1.21.1-3.26.27.2292.jar`) + **Sophisticated Core** — Great for carrying TaCZ ammo, attachments, and loot.
- **Tom's Simple Storage Mod** (`toms_storage-1.21-2.4.2.jar`) — Simple, lag-free base storage network.
- **Waystones** (`waystones-neoforge-1.21.1-21.1.48.jar`) + **Balm** — Chill fast travel between bases.
- **Comforts** (`comforts-neoforge-9.0.5+1.21.1.jar`) — Sleeping bags & hammocks without overwriting your respawn point.
- **Corpse** (`corpse-neoforge-1.21.1-1.1.22.jar`) — Keeps your TaCZ guns and gear safe on death.
- **Carry On** (`carryon-neoforge-1.21.1-2.2.8.jar`) — Pick up chests and passive mobs.
- **Nature's Compass** (`NaturesCompass-1.21.1-3.4.0-neoforge.jar`) — Locate biomes directly instead of generating laggy chunks.
- **Xaero's Minimap** + **Xaero's World Map** — Lightweight map and waypoints.
- **EMI** (`emi-1.1.24+1.21.1+neoforge.jar`) — Fast, lightweight recipe & item viewer.
- **Jade** (`Jade-1.21.1-NeoForge-15.11.0.jar`) — Block/entity info tooltip.
- **AppleSkin** (`appleskin-neoforge-mc1.21-3.0.9.jar`) — Hunger/saturation preview.
- **Mouse Tweaks** (`MouseTweaks-neoforge-mc1.21-2.26.1.jar`) — Smooth inventory dragging/scrolling.
