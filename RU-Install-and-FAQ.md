
# 📖 Руководство по установке и настройке

## 🔽 Установка клиента (Одиночная игра / Подключение к серверу)
1. **Скачайте модпак** с [Modrinth](https://modrinth.com/modpack/pyrocraft-create/versions).
2. **Установите модпак** в ваш лаунчер:
   - Modrinth App  
   - Prism Launcher  
   - X Minecraft  
   - ATLauncher  
   - MultiMC  
   - CurseForge
3. **Скачайте и установите [FTB Quests](https://www.curseforge.com/minecraft/mc-mods/ftb-quests)** и его зависимости:  
   - [FTB Library](https://www.curseforge.com/minecraft/mc-mods/ftb-library-forge)  
   - [FTB Teams](https://www.curseforge.com/minecraft/mc-mods/ftb-teams-forge)  
   - [Architectury API](https://www.curseforge.com/minecraft/mc-mods/architectury-api)  
   - *(и любые другие, необходимые для FTB Quests)*  

   Поместите `.jar` файлы в папку `mods` вашей сборки.  
   ⚠️ *FTB-моды являются эксклюзивными для CurseForge и не могут быть включены в загрузку с Modrinth.*
4. Запустите игру и убедитесь, что всё работает корректно.

---

## 🖥️ Установка сервера
1. **Скачайте серверный пакет** из [релизов на GitHub](https://github.com/PyroByteTeam/PyroCraft-Modpack/releases).  
   *(Из-за ограничения размера на Modrinth серверный пакет доступен только на GitHub.)*
2. Распакуйте содержимое архива в новую папку.
3. **Скачайте Forge 1.20.1 – сборка 47.4.6** с [официального сайта Forge](https://files.minecraftforge.net/).
4. Поместите `forge-1.20.1-47.4.6-server.jar` в папку сервера.
5. Запустите сервер один раз, чтобы сгенерировались конфиги.
6. Примите лицензионное соглашение, отредактировав `eula.txt`.
7. Запустите сервер снова.  
   *(Вы можете использовать неофициальное ядро сервера, но убедитесь, что версия Forge совпадает точно.)*

---

## ⚠️ Примечания
- **Forge server jar в серверный пакет не входит** — его нужно скачать вручную.  
- Убедитесь, что **FTB Quests и его зависимости** установлены как на **клиенте**, так и на **сервере**.  
- Для стабильной работы выделите не менее:
  - **8 ГБ ОЗУ** для клиента  
  - **10 ГБ ОЗУ** для сервера (в зависимости от количества игроков)  
- Если сервер выключается без причины, выделите больше ОЗУ.  