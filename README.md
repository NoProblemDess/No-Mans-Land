# No Man’s Land — Windows 10/11 compatibility launcher

[Releases / Релизы](https://github.com/NoProblemDess/No-Mans-Land/releases)

## English

**Public Alpha 0.1**

Release archives are being prepared for download.

An unofficial compatibility patch for the Steam edition of No Man’s Land on Windows 10 and 11.

### Which edition should I download?

- **Lite** is for players who want to keep the game language selected in Steam.
- **Full** lets you switch the game between English, French, German, Polish and Russian in the launcher. It adds restored German CDV voice acting and an option to enable restored Polish hero responses.

Both editions include the same core fixes for crashes, saves, text and audio. They offer borderless fullscreen, a resizable window, in-game interface scaling and a choice of graphics backends. The launcher supports all five languages independently of the game language.

### Installation

1. Install No Man’s Land through Steam. Close the game and launcher if either is open.
2. In your Steam library, open the game’s **Properties → Installed Files → Browse**.
3. Extract the entire ZIP into that folder. Confirm replacement of `NML.exe`. The `NMLCompat` folder should be next to it.
4. Click **Play** in Steam, choose your settings in the launcher, then click **Play** in the launcher.

To restore the original launch, close the game and launcher and select **Verify integrity of game files** in Steam.

### Why is there a second copy in AppData?

On the first launch, the launcher creates one working copy under `%LOCALAPPDATA%\NMLCompat`. The patch uses that folder for game files that need changing, selected language assets, configuration and saves. The Steam installation remains the source for game data. Each subsequent launch reuses the same working folder, including after a language change. Make room for one additional copy of the game on the drive that holds your Windows profile.

## Русский

**Публичная альфа-версия 0.1**

Архивы для скачивания готовятся.

Неофициальная адаптация Steam-версии No Man’s Land для Windows 10 и 11.

### Какую редакцию скачать?

- **Lite** подойдёт, если вас устраивает язык игры, выбранный в Steam.
- **Полная версия** позволяет переключать язык игры в лаунчере между английским, французским, немецким, польским и русским. Она добавляет восстановленную немецкую озвучку CDV и возможность включить восстановленные польские реплики героев.

В обеих редакциях одинаковые основные исправления вылетов, сохранений, текста и звука. Доступны полноэкранный режим без рамки, окно с изменяемым размером, масштабирование игрового интерфейса и выбор графического модуля. Интерфейс лаунчера доступен на всех пяти языках. Его язык можно менять независимо от языка игры.

### Установка

1. Установите No Man’s Land в Steam. Закройте игру и лаунчер, если они открыты.
2. В библиотеке Steam откройте **Свойства → Установленные файлы → Обзор**.
3. Распакуйте весь ZIP в открывшуюся папку. Подтвердите замену `NML.exe`. Рядом с ним должна появиться папка `NMLCompat`.
4. Нажмите **Играть** в Steam, выберите настройки и нажмите **Играть** в лаунчере.

Чтобы вернуть исходный запуск, закройте игру и лаунчер и выберите **Проверить целостность файлов игры** в Steam.

### Зачем создаётся копия в AppData?

При первом запуске лаунчер создаёт одну рабочую копию в `%LOCALAPPDATA%\NMLCompat`. В ней применяются исправления, меняются языковые файлы и хранятся настройки и сохранения. Установка Steam служит источником игровых ресурсов. При повторном запуске и смене языка лаунчер использует ту же рабочую папку. На диске с профилем Windows понадобится место ещё для одной копии игры.
