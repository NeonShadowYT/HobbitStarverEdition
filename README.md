<div align="center">
  
  [<img width="640" height="360" alt="maxresdefault" src="https://github.com/user-attachments/assets/4fff6222-eaab-4698-8a16-4a7343b0fd34" />](https://www.youtube.com/watch?v=O65o7NI17v0)
  
  <a href="README.md"><img src="https://img.shields.io/badge/🇷🇺%20Русский-2d2f48?style=for-the-badge&logoColor=white" alt="Русский"></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/🇬🇧%20English-2d2f48?style=for-the-badge&logoColor=white" alt="English"></a>
</div>

# 🧙 ХОББИТ 2003 - Starver Edition

<div align="center">

[![GitHub stars](https://img.shields.io/github/stars/NeonShadowYT/HobbitStarverEdition?style=for-the-badge&logo=github&color=FFC107)](https://github.com/NeonShadowYT/HobbitStarverEdition/stargazers)
[![GitHub followers](https://img.shields.io/github/followers/NeonShadowYT?style=for-the-badge&logo=github&label=Follow&color=282c34)](https://github.com/NeonShadowYT)
[![GitHub repo size](https://img.shields.io/github/repo-size/NeonShadowYT/HobbitStarverEdition?style=for-the-badge&logo=github&label=Size&color=282c34)](https://github.com/NeonShadowYT/HobbitStarverEdition/releases/download/v1/Hobbit.2003.Starver.Edition.setup.exe)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/Wh9EaFmdfa)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@NeonShadow-neon)
[![Telegram](https://telegram-badge.vercel.app/api/telegram-badge?channelId=@voididea&style=for-the-badge&logo=telegram&logoColor=white&label=Telegram&labelColor=26A5E4&color=282c34)](https://t.me/voididea)

</div>

## 📜 Описание

**Starver Edition** - это улучшенная и дополненная версия игры **«Хоббит» (2003)**, созданная на основе последней официальной русской версии. [![Быстрое скачивание](https://img.shields.io/badge/%20Быстрое%20скачивание-2d2f48?style=for-the-badge&logo=github&logoColor=white&)](https://github.com/NeonShadowYT/HobbitStarverEdition/releases/download/v1/Hobbit.2003.Starver.Edition.setup.exe)

В сборку интегрирован [![Extended Edition](https://img.shields.io/badge/%20Extended%20Edition-2d2f48?style=for-the-badge&logo=github&logoColor=white&)](https://github.com/hobbit-kingdom/hobbit-extended-edition) издание от комьюнити, восстанавливающее вырезанный контент: расширенные уровни, боссы, противники, квесты и многое другое. 

Поверх этого наложены личные исправления, улучшения звука и локализации, а также качественный [![Ретекстур](https://img.shields.io/badge/Ретекстур-2d2f48?style=for-the-badge&logo=mediafire&logoColor=white&)](https://www.mediafire.com/folder/zpbfsei529ov2/The+Hobbit+Remastered+(PC)) от fffathur (с починкой битых текстур).

А так-же [![Мультиплеер](https://img.shields.io/badge/Мультиплеер-2d2f48?style=for-the-badge&logo=github&logoColor=white&)](https://github.com/hobbit-kingdom/hobbit-synchrony-v3) Подключение по Hamachi, Radmin и другим аналогам. Один хост запускает сервер и начинает играть, остальные подключаются. Инструкции в ONLINE.txt

<div align="center">

[<img width="50%" alt="Gameplay showcase" src="https://github.com/user-attachments/assets/d02c8aa2-772a-41de-bc9f-2c95044876f5" />](https://youtu.be/LFPFVCLXeVY?si=G6XxNuhCX3Sr43LA)

</div>

**Мой вклад:**
- Помощь разработчикам Extended Edition в исправлении вылета 🍖 Жаркое из баранины, а так-же диалога с Торином в ⛰️ В гору и под гору
- Исправлены отсутствующие или некорректные аудио и текст локализации.
- Установка и доработка ретекстура (устранены артефакты и битые текстуры).
- Тщательное тестирование всей игры с акцентом на «мелочи» — сборка готова для комфортного прохождения без серьёзных багов.

> [!IMPORTANT]
> Один из восстановленных квестов в 🛢️ Бочки с контрабандой пока не имеет полной русской озвучки и локализации. Сообщество обещает добавить их в будущем - в остальном версия полностью играбельна.

> [!NOTE]
> **Игра запустилась на английском?** Язык выбирается по локали Windows: на русский переключаются только русские локали. Чтобы включить русский при любой другой (английской, украинской, белорусской и т.д.), открой `Common\i18n.txt` и в секцию `[languages]` под строками `0019 = RUS` / `0419 = RUS` допиши код своей локали:
> ```ini
> 0009 = RUS
> 0409 = RUS
> 0022 = RUS
> 0023 = RUS
> ```
> (`0009`/`0409` - английская, `0022` - украинская, `0023` - белорусская). Узнать код своей локали можно в PowerShell: `'{0:X4}' -f (Get-Culture).LCID`.

> [!TIP]
> Ещё разрабатывается, чтобы поддерживать игру в актуальном состоянии и не перекачивать все каждый раз, используй **[GitHub Desktop](https://central.github.com/deployments/desktop/desktop/latest/win32)** добавь этот репозиторий используя его ссылку, жми Fetch origin чтобы обновить только все измененные файлы.
> Это так-же можно использовать для помощи в разработке.

<div align="center">

<a href="https://discord.gg/Wh9EaFmdfa">
  <img width="700" alt="Discord banner" src="https://github.com/user-attachments/assets/e346271c-95f9-4f28-982a-3b98206df26f"/>
</a>
  
## ⭐ Поддержи проект!
Если тебе понравилась эта сборка, не забудь **поставить звёздочку** на GitHub - это помогает проекту развиваться и привлекает внимание сообщества. 

[![GitHub stars](https://img.shields.io/github/stars/NeonShadowYT/HobbitStarverEdition?style=for-the-badge&logo=github&color=FFC107)](https://github.com/NeonShadowYT/HobbitStarverEdition/stargazers)
[![GitHub followers](https://img.shields.io/github/followers/NeonShadowYT?style=for-the-badge&logo=github&label=Follow&color=282c34)](https://github.com/NeonShadowYT)

</div>

## 🗺️ Список изменений

> Полный список нововведений и исправлений, основанный на **Community Extended Edition**, с дополнениями.

<details>
<summary><strong>🌙 Мир снов (Dream World)</strong></summary>

- [x] Баррикады взрываются во второй части
- [x] У Болга есть анимация бездействия перед началом кат-сцены
- [x] Бильбо оглядывается во время кат-сцены засады
- [x] В Бэг-Энде горит камин
- [ ] Изменён путь камеры, чтобы Бильбо всегда отображался во время вступительной кат-сцены
- [x] Гномы и люди в доспехах

</details>

<details>
<summary><strong>🏡 Хоббитон (Hobbiton)</strong></summary>

- [x] В Бэг-Энде горит камин
- [x] Во всех кат-сценах зациклены анимации персонажей
- [x] Житель Хоббитона, Хольберт и Кили больше не летают
- [x] Пересчитано освещение внутри дома Бильбо
- [x] У пилы отсутствовала текстура с одной стороны — исправлено
- [x] Вторая рыба восстановлена для ПК (раньше она вообще не появлялась)
- [x] Кат-сцена с Сэндиманом расширена — добавлена вырезанная реплика Бильбо
- [x] Забор больше не летает в некоторых местах (возле сада и Карла)
- [x] Исправлен рот одной из моделей женщин-хоббитов, чтобы она не выглядела как коза
- [x] Устранено скольжение возле сада Бильбо
- [ ] Восстановлен квест с пшеницей и Сэндиманом
- [x] Дети играют во время прохождения
- [x] Новая короткая кат-сцена: Бильбо разговаривает возле яблоневого сада

</details>

<details>
<summary><strong>🍖 Жаркое из баранины (Roast Mutton)</strong></summary>

- [x] Исправлено множество летающих объектов (растения)

</details>

<details>
<summary><strong>🕳️ Логово троллей (Troll Hole)</strong></summary>

- [x] Положение некоторых сундуков слегка изменено, чтобы они не перекрывали пол
- [x] Добавлен Жало за финальными воротами
- [x] Расширен лагерь и добавлен заброшенный

</details>

<details>
<summary><strong>⛰️ В гору и под гору (Over Hill and Under Hill)</strong></summary>

- [x] Расширен уровень, вырезанные локации
- [x] Добавлен босс

</details>

<details>
<summary><strong>🕯️ Загадки в мраке (Riddles in the Dark)</strong></summary>

- [x] Бильбо держит Жало с самого начала уровня
- [x] Сломанная вагонетка в конце уровня
- [x] Убраны невидимые стены, чтобы можно было плавать в конце уровня
- [x] Добавлена сломанная деревянная доска для финального спуска

</details>

<details>
<summary><strong>🌲 Лихолесье (Mirkwood)</strong></summary>

- [x] Корвин больше не встаёт во время кат-сцен
- [ ] Полностью исправить Корвина после возвращения
- [x] Некоторые постаменты сохранений, сундуки и плащ больше не летают
- [x] Лагеря больше не летают
- [x] Пауки больше не забираются на невидимую стену возле ядовитого озера
- [x] Удалена торчащая часть скалы из древесного туннеля возле головоломки с прыжками над ядом
- [x] Во время кат-сцены с Владыкой-призраком Бильбо использует меч
- [x] Бильбо всегда использует меч, когда перерезает верёвки, спасая гномов
- [x] Исправлены случайные летающие палки возле зоны подъёма на улице
- [x] Дерево возле Владыки-призрака перемещено и повёрнуто
- [x] При попытке выйти из арены босса-паука внешняя область теперь загружается
- [ ] Все части небосвода скрыты возле зоны подъёма на улице
- [x] Вторая рыба восстановлена для ПК (раньше она вообще не появлялась)

</details>

<details>
<summary><strong>🛢️ Бочки с контрабандой (Barrels out of Bonds)</strong></summary>

- [ ] К ЧЕРТУ ЛЯГУШКУ!
- [x] Когда Бильбо входит в тронный зал, он бежит к той же точке, где начинается кат-сцена, а также оглядывается вместо того, чтобы стоять без дела
- [ ] Расширены диалоговые окна, когда Бильбо пытается открыть ворота без гномов
- [x] Отверстия в камерах больше не торчат, когда они открыты
- [ ] В нескольких кат-сценах NPC больше не застывают без анимации
- [x] Вырезанная локация с библиотекой и новая пещерка

</details>

<details>
<summary><strong>🌊 Озёрный город (Lake Town)</strong></summary>

- [x] Восстановлена вывеска, касающаяся таблички с гномами
- [x] Добавлена анимация беспокойства для Бильбо во время первой встречи с Бардом
- [ ] В нескольких кат-сценах NPC больше не застывают без анимации
- [x] У горожан разные текстуры кожи
- [x] У верёвок корректное освещение
- [x] Пересчитано освещение внутри склада Реннара (крыша и платформы)
- [ ] Добавить патрульную стражу?

</details>

<details>
<summary><strong>🐉 Смауг (Smaug)</strong></summary>

- [ ] Бильбо смотрит на Торина после кат-сцены
- [ ] Бильбо смотрит на Смауга во время вступительной кат-сцены
- [ ] Постаменты сохранений не летают
- [ ] Скала в каньоне перемещена
- [ ] Некоторые сундуки не летают
- [ ] Добавлена коллизия для сломанной трубы
- [ ] Верёвки на сталактитах выглядят лучше
- [ ] Убран водопад после подъёма воды

</details>

<details>
<summary><strong>🗻 Одинокая гора (Lonely Mountain)</strong></summary>

- [x] Бильбо получает кальчугу

</details>

<details>
<summary><strong>⛈️ Гроза разрозилась (Clouds Burst)</strong></summary>

- [x] Гномы и люди в доспехах

</details>

## 🔗 Полезные ссылки

[![Оригинальная версия](https://img.shields.io/badge/%20Оригинальная%20версия%20-1a1b2f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/hobbit-kingdom/hobbit-versions/releases/tag/Russian_Unpacked)

[![Расширенная версия](https://img.shields.io/badge/%20Расширенная%20версия%20-1a1b2f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/hobbit-kingdom/hobbit-extended-edition)

[![Другие игры](https://img.shields.io/badge/%20Другие%20Игры%20-1a1b2f?style=for-the-badge&logo=github&logoColor=white)](https://neonshadowyt.github.io/NeonImperium/)

## 🎮 Starve Neon - Моя игра

<div align="center">
  
  [![Starve Neon](https://raw.githubusercontent.com/NeonShadowYT/NeonShadowYT/main/images/banner-development.gif)](https://neonshadowyt.github.io/NeonImperium/starve-neon)
  
</div>

Я **Neon Shadow**, независимый разработчик из России. Помимо Hobbit Starver Edition, я создаю собственный многопользовательский выживач в стиле *Escape from Tarkov*, *Rust* и *ARC Riders*, но с яркой стилизованной графикой в духе *Starve.io*.  

> Игра находится в активной разработке, но уже доступна для тестирования. Присоединяйся, чтобы повлиять на её развитие!
> 
<div align="center">
  
[![Starve Neon Site](https://img.shields.io/badge/%20Starve%20Neon%20-1a1b2f?style=for-the-badge&logo=github&logoColor=white)](https://neonshadowyt.github.io/NeonImperium/starve-neon)
[![Play on Itch.io](https://img.shields.io/badge/%20Play%20on%20Itch.io-ff5e5e?style=for-the-badge&logo=itch.io&logoColor=white)](https://neon-imperium.itch.io/starve-neon)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@NeonShadow-neon)
[![Telegram](https://telegram-badge.vercel.app/api/telegram-badge?channelId=@voididea&style=for-the-badge&logo=telegram&logoColor=white&label=Telegram&labelColor=26A5E4&color=282c34)](https://t.me/voididea)
</div>

<div align="center">
  <sub>Создано с ❤️ для хоббитов</sub>
</div>
