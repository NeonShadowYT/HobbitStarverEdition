<div align="center">
  
  [<img width="640" height="360" alt="maxresdefault" src="https://github.com/user-attachments/assets/4fff6222-eaab-4698-8a16-4a7343b0fd34" />](https://www.youtube.com/watch?v=O65o7NI17v0)
  
  <a href="README.md"><img src="https://img.shields.io/badge/🇷🇺%20Russian-2d2f48?style=for-the-badge&logoColor=white" alt="Russian"></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/🇬🇧%20English-2d2f48?style=for-the-badge&logoColor=white" alt="English"></a>
</div>

# 🧙 HOBBIT 2003 - Starver Edition

<div align="center">

[![GitHub stars](https://img.shields.io/github/stars/NeonShadowYT/HobbitStarverEdition?style=for-the-badge&logo=github&color=FFC107)](https://github.com/NeonShadowYT/HobbitStarverEdition/stargazers)
[![GitHub followers](https://img.shields.io/github/followers/NeonShadowYT?style=for-the-badge&logo=github&label=Follow&color=282c34)](https://github.com/NeonShadowYT)
[![GitHub repo size](https://img.shields.io/github/repo-size/NeonShadowYT/HobbitStarverEdition?style=for-the-badge&logo=github&label=Size&color=282c34)](https://github.com/NeonShadowYT/HobbitStarverEdition/releases/download/v1/Hobbit.2003.Starver.Edition.setup.exe)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/Wh9EaFmdfa)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@NeonShadow-neon)
[![Telegram](https://telegram-badge.vercel.app/api/telegram-badge?channelId=@voididea&style=for-the-badge&logo=telegram&logoColor=white&label=Telegram&labelColor=26A5E4&color=282c34)](https://t.me/voididea)

</div>

## 📜 Description

**Starver Edition** is an enhanced and expanded version of the game **"The Hobbit" (2003)**, built upon the latest official Russian release. [![Quick Download](https://img.shields.io/badge/%20Quick%20Download-2d2f48?style=for-the-badge&logo=github&logoColor=white&)](https://github.com/NeonShadowYT/HobbitStarverEdition/releases/download/v1/Hobbit.2003.Starver.Edition.setup.exe)

The pack integrates the [![Extended Edition](https://img.shields.io/badge/%20Extended%20Edition-2d2f48?style=for-the-badge&logo=github&logoColor=white&)](https://github.com/hobbit-kingdom/hobbit-extended-edition) release from the community, which restores cut content: expanded levels, bosses, enemies, quests, and much more.

On top of that, personal fixes, audio improvements, localization tweaks, and a high-quality [![Retexture](https://img.shields.io/badge/Retexture-2d2f48?style=for-the-badge&logo=mediafire&logoColor=white&)](https://www.mediafire.com/folder/zpbfsei529ov2/The+Hobbit+Remastered+(PC)) by fffathur (with broken textures repaired) have been applied.

Also includes [![Multiplayer](https://img.shields.io/badge/Multiplayer-2d2f48?style=for-the-badge&logo=github&logoColor=white&)](https://github.com/hobbit-kingdom/hobbit-synchrony-v3) connection via Hamachi, Radmin, and other VPN alternatives. One host starts the server and begins playing, others connect. Instructions are in ONLINE.txt

<div align="center">

[<img width="50%" alt="Gameplay showcase" src="https://github.com/user-attachments/assets/d02c8aa2-772a-41de-bc9f-2c95044876f5" />](https://youtu.be/LFPFVCLXeVY?si=G6XxNuhCX3Sr43LA)

</div>

**My contributions:**
- Helped Extended Edition developers fix a crash with 🍖 Roast Mutton, as well as the dialogue with Thorin in ⛰️ Over Hill and Under Hill
- Fixed missing or incorrect audio and localization text.
- Installed and refined the retexture (eliminated artifacts and broken textures).
- Thoroughly tested the entire game with a focus on "little things" — the pack is ready for a comfortable playthrough without major bugs.

> [!IMPORTANT]
> One of the restored quests in 🛢️ Barrels out of Bonds does not yet have full Russian voiceover and localization. The community promises to add them in the future - otherwise, the version is fully playable.

> [!NOTE]
> **Game started in English but you want Russian?** The language is picked from your Windows locale, and only Russian locales map to Russian. To force Russian on any other locale, open `Common\i18n.txt` and, in the `[languages]` section below `0019 = RUS` / `0419 = RUS`, add your locale code:
> ```ini
> 0009 = RUS
> 0409 = RUS
> ```
> (`0009`/`0409` - English, `0022` - Ukrainian, `0023` - Belarusian). You can find your locale code in PowerShell: `'{0:X4}' -f (Get-Culture).LCID`.

> [!TIP]
> Still in development to keep the game up-to-date and avoid re-downloading everything each time, use **[GitHub Desktop](https://central.github.com/deployments/desktop/desktop/latest/win32)**, add this repository using its URL, and click Fetch origin to update only the changed files.
> This can also be used to help with development.

<div align="center">

<a href="https://discord.gg/Wh9EaFmdfa">
  <img width="700" alt="Discord banner" src="https://github.com/user-attachments/assets/e346271c-95f9-4f28-982a-3b98206df26f"/>
</a>
  
## ⭐ Support the Project!
If you like this pack, don't forget to **star it on GitHub** - it helps the project grow and gets the community's attention.

[![GitHub stars](https://img.shields.io/github/stars/NeonShadowYT/HobbitStarverEdition?style=for-the-badge&logo=github&color=FFC107)](https://github.com/NeonShadowYT/HobbitStarverEdition/stargazers)
[![GitHub followers](https://img.shields.io/github/followers/NeonShadowYT?style=for-the-badge&logo=github&label=Follow&color=282c34)](https://github.com/NeonShadowYT)

</div>

## 🗺️ Changelog

> Full list of new features and fixes, based on the **Community Extended Edition**, with additions.

<details>
<summary><strong>🌙 Dream World</strong></summary>

- [x] Barricades explode in the second part
- [x] Bolg has an idle animation before the cutscene starts
- [x] Bilbo looks around during the ambush cutscene
- [x] The fireplace is lit in Bag End
- [ ] Camera path changed so Bilbo is always visible during the intro cutscene
- [x] Dwarves and humans in armor

</details>

<details>
<summary><strong>🏡 Hobbiton</strong></summary>

- [x] The fireplace is lit in Bag End
- [x] Character animations are looped in all cutscenes
- [x] Hobbiton resident, Holbert, and Kili no longer float
- [x] Lighting inside Bilbo's house has been recalculated
- [x] The saw was missing a texture on one side — fixed
- [x] The second fish has been restored for PC (previously it didn't appear at all)
- [x] The cutscene with Sandyman has been expanded — Bilbo's cut dialogue line has been added
- [x] The fence no longer floats in some places (near the garden and Carl)
- [x] Fixed the mouth of one of the female hobbit models so she no longer looks like a goat
- [x] Eliminated sliding near Bilbo's garden
- [ ] Restored the wheat and Sandyman quest
- [x] Children play during the walkthrough
- [x] New short cutscene: Bilbo talks near the apple orchard

</details>

<details>
<summary><strong>🍖 Roast Mutton</strong></summary>

- [x] Fixed many floating objects (plants)

</details>

<details>
<summary><strong>🕳️ Troll Hole</strong></summary>

- [x] Position of some chests slightly adjusted so they don't overlap the floor
- [x] Sting added behind the final gate
- [x] Expanded camp and added an abandoned one

</details>

<details>
<summary><strong>⛰️ Over Hill and Under Hill</strong></summary>

- [x] Level expanded, cut locations added
- [x] Boss added

</details>

<details>
<summary><strong>🕯️ Riddles in the Dark</strong></summary>

- [x] Bilbo holds Sting from the very start of the level
- [x] Broken minecart at the end of the level
- [x] Invisible walls removed to allow swimming at the end of the level
- [x] Broken wooden plank added for the final descent

</details>

<details>
<summary><strong>🌲 Mirkwood</strong></summary>

- [x] Corvin no longer stands up during cutscenes
- [ ] Fully fix Corvin after his return
- [x] Some save pedestals, chests, and the cloak no longer float
- [x] Camps no longer float
- [x] Spiders no longer climb onto an invisible wall near the poison lake
- [x] Removed a protruding rock from the tree tunnel near the poison jump puzzle
- [x] During the cutscene with the Necromancer, Bilbo uses his sword
- [x] Bilbo always uses his sword when cutting ropes to save the dwarves
- [x] Fixed random floating sticks near the outdoor climb area
- [x] Tree near the Necromancer moved and rotated
- [x] When trying to leave the spider boss arena, the outdoor area now loads
- [ ] All skybox parts are hidden near the outdoor climb area
- [x] The second fish has been restored for PC (previously it didn't appear at all)

</details>

<details>
<summary><strong>🛢️ Barrels out of Bonds</strong></summary>

- [ ] TO HELL WITH THE FROG!
- [x] When Bilbo enters the throne room, he runs to the same spot where the cutscene starts, and also looks around instead of standing idle
- [x] Dialog boxes expanded when Bilbo tries to open the gate without the dwarves
- [x] Holes in the cells no longer stick out when opened
- [ ] In several cutscenes, NPCs no longer freeze without animation
- [x] Cut library location and a new cave added

</details>

<details>
<summary><strong>🌊 Lake Town</strong></summary>

- [x] Restored the sign concerning the dwarves' plaque
- [x] Added an anxious animation for Bilbo during the first meeting with Bard
- [ ] In several cutscenes, NPCs no longer freeze without animation
- [x] Townspeople have different skin textures
- [x] Ropes have correct lighting
- [x] Lighting inside Rennar's warehouse has been recalculated (roof and platforms)
- [ ] Add patrolling guards?

</details>

<details>
<summary><strong>🐉 Smaug</strong></summary>

- [ ] Bilbo looks at Thorin after the cutscene
- [ ] Bilbo looks at Smaug during the intro cutscene
- [ ] Save pedestals don't float
- [ ] Rock in the canyon moved
- [ ] Some chests don't float
- [ ] Collision added for the broken pipe
- [ ] Ropes on stalactites look better
- [ ] Waterfall removed after the water rises

</details>

<details>
<summary><strong>🗻 Lonely Mountain</strong></summary>

- [x] Bilbo receives the mithril shirt

</details>

<details>
<summary><strong>⛈️ Clouds Burst</strong></summary>

- [x] Dwarves and humans in armor

</details>

## 🔗 Useful Links

[![Original Version](https://img.shields.io/badge/%20Original%20Version-1a1b2f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/hobbit-kingdom/hobbit-versions/releases/tag/Russian_Unpacked)

[![Extended Version](https://img.shields.io/badge/%20Extended%20Version-1a1b2f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/hobbit-kingdom/hobbit-extended-edition)

[![Other Games](https://img.shields.io/badge/%20Other%20Games-1a1b2f?style=for-the-badge&logo=github&logoColor=white)](https://neonshadowyt.github.io/NeonImperium/)

## 🎮 Starve Neon - My Game

<div align="center">
  
  [![Starve Neon](https://raw.githubusercontent.com/NeonShadowYT/NeonShadowYT/main/images/banner-development.gif)](https://neonshadowyt.github.io/NeonImperium/starve-neon)
  
</div>

I'm **Neon Shadow**, an independent developer from Russia. Besides Hobbit Starver Edition, I'm creating my own multiplayer survival game in the style of *Escape from Tarkov*, *Rust*, and *ARC Riders*, but with vibrant stylized graphics reminiscent of *Starve.io*.

> The game is in active development but is already available for testing. Join in to influence its development!

<div align="center">
  
[![Starve Neon Site](https://img.shields.io/badge/%20Starve%20Neon-1a1b2f?style=for-the-badge&logo=github&logoColor=white)](https://neonshadowyt.github.io/NeonImperium/starve-neon)
[![Play on Itch.io](https://img.shields.io/badge/%20Play%20on%20Itch.io-ff5e5e?style=for-the-badge&logo=itch.io&logoColor=white)](https://neon-imperium.itch.io/starve-neon)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@NeonShadow-neon)
[![Telegram](https://telegram-badge.vercel.app/api/telegram-badge?channelId=@voididea&style=for-the-badge&logo=telegram&logoColor=white&label=Telegram&labelColor=26A5E4&color=282c34)](https://t.me/voididea)
</div>

<div align="center">
  <sub>Made with ❤️ for hobbits</sub>
</div>
