# ❓ PyroCraft FAQ & Troubleshooting

This page covers common issues players may encounter while using the PyroCraft modpack.  
If you don’t see your problem listed here, please open an [issue on GitHub](https://github.com/PyroByteTeam/PyroCraft-Modpack/issues).

---

## General Issues

### 🔄 Game doesn’t start or crashes on launch
- Make sure you are using **Minecraft 1.20.1** with **Forge 47.4.6**.  
- Allocate **at least 8 GB of RAM** in your launcher.  
- Ensure you installed **FTB Quests + dependencies** as described in the [Installation Guide](https://github.com/PyroByteTeam/PyroCraft-Modpack/wiki/EN-Install-and-FAQ).  
- Update your graphics drivers and Java runtime.  

---

### 📦 Missing FTB Quests
- FTB mods (Quests, Library, Teams) are not bundled due to licensing restrictions.  
- You need to **manually download and add them** (see the [Installation Guide](https://github.com/PyroByteTeam/PyroCraft-Modpack/wiki/EN-Install-and-FAQ)).  
- Without them, the **quest system will not be available**.  

---

### 🌐 Can’t connect to a server
- Ensure both **client and server** have the **same mod versions**.  
- Make sure the server is running **Forge 47.4.6**.  
- If using a host, confirm that enough RAM is allocated (10 GB recommended).  

---

## Create Mod Issues

### 🏗️ Contraptions appear transparent or invisible
- If your contraptions from **Create** are transparent, but look fine with shaders:  
  👉 Run the command:  `/flywheel backend off`
- This switches rendering mode and usually resolves the issue.  

---

## Performance Issues

### 🖥️ Low FPS or stuttering
- Allocate **more RAM** (but don’t exceed 75% of your total system memory).  
- Lower render distance in video settings.  
- Disable heavy shaders or reduce shader quality.  

---

### 🌍 World loading is very slow
- Use a **fast SSD** for Minecraft installation and world saves.  
- Pre-generate chunks with a server utility (if running multiplayer).  
- Lower simulation and render distance.  

---

## Still Need Help?
If these steps don’t solve your issue:  
- Check our [GitHub Issues](https://github.com/PyroByteTeam/PyroCraft-Modpack/issues).  
- Open a new issue and include:  
- Crash log (`latest.log` or `crash-report.txt`)  
- Your system specs (RAM, CPU, GPU)  
- Steps to reproduce the problem  

We’ll do our best to help!