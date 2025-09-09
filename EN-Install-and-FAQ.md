# 📖 Installation & Configuration Guide

## 🔽 Client Installation (Singleplayer / Multiplayer Client)
1. **Download the modpack** from [Modrinth](https://modrinth.com/modpack/pyrocraft-create/versions).
2. **Install the modpack** into your preferred launcher:
   - Modrinth App  
   - Prism Launcher  
   - X Minecraft  
   - ATLauncher  
   - MultiMC  
   - CurseForge
3. **Download & install [FTB Quests](https://www.curseforge.com/minecraft/mc-mods/ftb-quests)** and its required dependencies:  
   - [FTB Library](https://www.curseforge.com/minecraft/mc-mods/ftb-library-forge)  
   - [FTB Teams](https://www.curseforge.com/minecraft/mc-mods/ftb-teams-forge)  
   - [Architectury API](https://www.curseforge.com/minecraft/mc-mods/architectury-api)  
   - *(and any others required by FTB Quests if there are any)*  

   Place the `.jar` files into the `mods` folder of your modpack instance.  
   ⚠️ *FTB mods are exclusive to CurseForge and cannot be bundled with the Modrinth download.*
4. Launch the game and ensure everything loads correctly.

---

## 🖥️ Server Installation
1. **Download the server pack** from the [GitHub Releases page](https://github.com/PyroByteTeam/PyroCraft-Modpack/releases).  
   *(The server pack is too large for Modrinth — only available on GitHub.)*
2. Extract the contents of the server pack into a new folder.
3. **Download Forge 1.20.1 – build 47.4.6** server jar from the [official Forge website](https://files.minecraftforge.net/).
4. Place the `forge-1.20.1-47.4.6-server.jar` into the server folder.
5. Run the server once to generate configs.
6. Accept the EULA by editing `eula.txt`.
7. Start the server again.  
   *(You can use a non-official server core, but make sure the Forge version is exactly the same.)*

---

## ⚠️ Notes
- The **server pack does not include the Forge server jar** — you must download it manually.  
- Ensure that **FTB Quests and its dependencies** are installed on both **client and server** for full functionality.  
- Allocate at least:
  - **8 GB RAM** for the client  
  - **10 GB RAM** for the server (depending on player count)  
- If your server shuts down unexpectedly, allocate more RAM.  