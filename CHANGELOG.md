# Changelog

All notable changes to this project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project follows [Semantic Versioning](https://semver.org/).

---

## [2.5.5] - 2026-12-31

### Added
* ***Badge positions* window**, opened with the *Badges…* button next to the frame sets. The corner of the disc counter and of the emulator / launcher icon can be set for all games or for chosen items, and the existing covers can be updated.
* **Own badge positions for a game.** In *Adjust position…* of the card the badges are dragged to any corner. Library tiles use the same corners.
* ***Multi-disc* filter** in the file panels and in the library.
* **Disc icon in the file panels** for multi-disc games. A disc file shows its own number, other rows show the number of discs.
* **Badges and disc counter on animated covers** (GIF, APNG, animated WebP).
* **Progress bar for long cover operations** started from the frame sets window, the settings, the profiles and the launcher tabs.

### Changed
* **The frame, the badge and the disc counter are chosen independently** in the frame menu. Changing the frame no longer touches the badge.
* **Badges follow the emulator or wrapper.** When it is changed, the icon on the covers is replaced or removed.
* **The library rereads changed covers** and moves the badges on its tiles without reopening.

### Fixed
* **CMYK JPEG covers had distorted colours** after a frame or a badge was applied.
* **The cover animation hid the spinner** while a frame or a badge was being built.

---

## [2.5.4] - 2026-12-30

### Added
* ***Add…* row in the *Launch* and *ROM* lists.** It is always at the bottom of the open list, also when the list has a single entry. In merged games the *ROM* list has it too.
* **Removal of added ROM files.** Files added to a game now have the same cross as the discs. The file stays on the disk, the main ROM cannot be removed.
* **Number of discs on the disc stack** in the library, the ROM card and on Steam covers.
* ***Multi-disc* caption** next to the disc stack in the card.

### Changed
* **The folder button only opens the folder.** Files are added with the *Add…* row. In the ROM card the chosen files, or the folders that hold them, are selected in Explorer.
* **Adding ROM files:** several files can be picked for any game, and the files already in the list are selected in the dialog. Disc images form a multi-disc set; other files are added to the list and no longer replace the ROM.
* ***Arguments* show the file chosen in the *ROM* list**, such as another disc or version. With *Ask at launch* and two or more ticked files `{rom}` is shown instead. The main file is still the one saved.
* **RetroArch core from the profile:** the item is named `From profile: <core>` and is offered only when the profile arguments contain `-L`.
* **RetroArch in the *Change emulator* menu** has a single check mark without core names; cores are marked in the submenu only.
* **The list of versions and discs is wider**, so long names with disc numbers fit.
* **The merged-game icon on library tiles** moved to the top left corner, next to the disc stack.
* **The disc stack stays in place** when the tile check box appears over it.
* **No library bar on tiles without libraries** (*N/A*).
* **The frame and collection menus of the launcher tabs** open under their buttons, aligned to the right edge.
* **The plus of *Create collection*** is grey. It turns green only on hover while the name is being typed.

### Fixed
* **A new merge erased the records of earlier ones**, and their merged-game icon disappeared.
* **With *One m3u* a previously picked disc stayed** in the arguments and the shortcut.
* **The `-L` core of the profile was erased** when the core from the profile was picked.
* **The core menu of the main window could not be opened** when no core was selected.
* **Cores in use were not marked** in the library core submenu for several selected games.

---

## [2.5.3] - 2026-12-29

### Added
* **Covers in the library backup.** A manual backup holds all pictures of the `grid` folder, automatic ones keep the icons and logo positions. Restore brings them back. Pictures are stored once in a shared `covers` folder, unused ones are removed with the backup.
* **Progress and *Cancel* for library backups**, the number of new pictures after a backup is created, and a *Delete* button next to *Create backup*.
* **List of files to launch for ordinary games.** The *Launch* field of the card offers several EXE / BAT files for the launch menu, with *Select all* / *Clear all*, adding several files at once and a cross to hide an unwanted one.
* **One *ROM* list for merged games.** The versions and their files are in one tree with archives, folders, checkboxes and *Ask at launch*. Discs can be reordered, and each version can start as one m3u or as separate discs.
* **Disc list in the ROM card.** Discs are added with the folder button, removed with the cross, excluded from the m3u with a checkbox and reordered for the m3u.
* **Multi-disc marks.** A stack of discs is shown on the library tiles and in the card, and the *Disc counter* item of the frame menu puts it on the Steam covers.
* **Check of WebView2 Runtime at start.** If it is missing, the program explains what it is for and installs it after your consent.
* **Progress of merging and splitting games** on the progress bar of the main window and the library.

### Changed
* **The launch option window is closer to Steam:** title, fonts (Motiva Sans from the Steam folder), radio buttons, smooth scrolling and no flicker on hover. File names are shown instead of full paths.
* **The launch option window opened from the program** shows the name and icon of the game.
* ***Ask at launch* is a row of the *Launch* / *ROM* list.** A choice remembered in the launch menu is shown in the card at once and can be reset there.
* **The wrapper is applied to whichever file is picked** with *Ask at launch*.
* **A game counts as merged only when it was merged with the button.** A multi-disc game alone has no chain icon or split item. Splitting keeps the discs together, the marks of each game and the Steam collections.
* **Frame menu:** *No frame* removes the frame, the badge and the disc counter; those three can be combined with each other.
* ***Change emulator* menu of the library** has the same core submenu as the card and the main window, and shows the cores in use.
* **The core menu of the card** is the same as on the main window.
* **The emulator, frame and wrapper menus of the library** are aligned to the right edge of their buttons and stay inside the window.
* **Faster start.** Missing components are downloaded on the loading window, FFmpeg only when it is needed.
* **The progress bar appears at once** when adding, moving, removing and updating games.
* **Unified icons:** thin crosses for clearing and a green plus without a circle.

### Fixed
* **A RetroArch core could not be picked in the *Change emulator* menu:** the choice was lost, the menu closed before *Apply*, and another emulator could be marked at the same time.
* **Removal from the library left data behind.** The launch list, hidden files, remembered choice and frame records are erased, the original upscaler DLLs are restored.
* **Games without a record in `localconfig.vdf` and changed collections** are written so that Steam keeps them and sends them to the cloud. The *circular reference* error on saving collections is fixed.
* **Changing the core in the ROM card** updates the ROM list at once and keeps the chosen file and discs.
* **A removed disc came back** when the card was opened again.
* **The launcher did not finish after the file menu was cancelled**, and the button in the card stayed *Stop*.
* **The cover source turned into *own*** after picking a Steam cover.
* ***Collapse all* missed the groups** that were still loading.
* **The library record of the program itself could not be ticked.**
* **The window stuttered while being dragged** during the background warm-up.
* **The Steam loading icon showed behind the launcher windows** in Big Picture.
* **The folder picker did not show files** and asked for an existing one.

### Removed
* **Diagnostics of games missing from collections**, added in 2.5.2.

---

## [2.5.2] - 2026-12-25

### Added
* **bsnes-classic** is in the emulator list (SNES / Super Famicom).
* **Official Steam art in the cover choice.** The Steam picture for the cover, horizontal cover, background or logo is offered as a separate variant.
* **Game logo in the Big Picture unpacking window.** The logo from the Steam library replaces the game name, with the unpacking caption under the progress bar. Without a logo the name stays.
* **Clickable `{rom}` in the hint of the *Arguments* field.** A click inserts the placeholder at the cursor or appends it at the end.
* **Diagnostics of games missing from collections.** The log records which shortcuts disappeared from which collection.

### Changed
* **Subfolders are shown in the ROM list**, so files with the same name can be told apart (`CUSA03173\eboot.bin`). Of equal names, the file with the shorter path comes first.
* **Launcher games take the game file from the launcher.** When the launcher reports the exe, the field is read-only and *Browse...* opens its folder.
* **Shortcuts that start through `SCLauncher.exe` show only the game exe** in the card. The wrapper and its arguments are kept on save and start.
* **The language of the launcher windows follows the Steam client**, with `config.ini` and the shortcut parameter as fallbacks.
* **The file menu of the launcher is closer to Steam** in Big Picture: scrolling, mouse and hold behaviour, repeat speed of the gamepad and arrow keys, key prompts.
* **The full-size cover preview keeps the proportions of the picture**, also when resized or maximized.
* **Faster check of frame transparency.** Thumbnails are downloaded in parallel with `curl.exe`, with the previous method as a fallback.
* **The card window shows the icon of the game**, or of the emulator or exe when the *Icon* slot is empty.

### Fixed
* **Games were not found on SteamGridDB because of an edition suffix** such as *Game of the Year Edition*.
* **The cover choice window could stay empty** while the frame list was updating in the background.
* **Frames with faint noise inside the window were detected wrongly.**
* **The red badge stayed after picking the already selected file** by hand. It now turns green.
* **A click on the page did not close the filter and sorting menus** of the cover choice.
* **An empty Steam tab after deleting games.** The filter, collection or search that hides everything is reset.
* **Battle.net windows flashed on screen** when a game was started.

---

## [2.5.1] - 2026-12-23

### Added
* **Launcher windows in the style of Steam.** The file menu of `SCLauncher.exe` looks like the Steam dialog *Select launch option*: the same colours, fonts, switch, check box, list tiles, scroll bar and *Cancel* button. The unpacking and message windows use the style of the Steam *Launching game* window.
* **Big Picture mode of the launcher windows.** The file menu repeats the Steam launch menu (10 lines with scrolling, the wheel and the gamepad), with the *Select* and *Back* hints, *Always use this option* at the bottom left and the *Don't ask again / Always ask* submenu on the right. The unpacking and error windows have their Big Picture look too.
* **Gamepad prompts as in Steam.** The button icons are taken from the Steam client and follow the last used input: XInput (coloured buttons), PlayStation, DInput (white buttons), keyboard or mouse.
* **Steam sounds in Big Picture** for moving, selecting, cancelling, the check box and the game start.
* **Live clock in the top bar of Big Picture.**
* **RB / R1 at start shows the file menu again**, like Shift.
* **Games from Microsoft Store.** The Xbox tab also shows UWP games installed to `WindowsApps`. A game without a poster gets a cover from SteamGridDB or, failing that, from the square picture of the Store.
* **New Epic Games Launcher.** Installed games of the new launcher (`com.epicgames.eglv2`) are read.
* **Cover from the launcher tile.** The choice of the vertical cover has the *From library* variant with the launcher badge.

### Changed
* **Sharp interface with Windows scaling.** The main window is stretched with GDI scaling; captions, buttons, check boxes and column headers in all windows stay sharp.
* **Big Picture windows follow the Steam *Interface scale* slider** and the Windows scaling, and open on the monitor where Steam is.
* **Launcher windows open in the centre of the Steam window** outside Big Picture.
* **The file menu is grouped with Steam on the taskbar** and is minimized together with all windows.
* **`SCLauncher.exe` has the same version as the program.** The separate number (57) is no longer used.

### Fixed
* **The D-pad did not move left and right** on DInput gamepads that report it as X / Y axes.
* **The cover language buttons lost a letter** with Windows scaling.
* **Blurred versions in the upscaler lists** with Windows scaling.
* **No message after a failed start of a ROM from an archive**, including RetroArch.

---

## [2.5.0] - 2026-12-21

### Added
* **Game name, icon and font of Steam in the launcher windows.** The file menu, the unpacking window and the message window of `SCLauncher.exe` show the name and icon of the game from its Steam shortcut instead of *Steam Commander*. The name is drawn in Motiva Sans (installed or taken from the Steam folder), white and larger, with a 32 px icon. If the shortcut is not found, the old title stays.
* **Launcher windows follow the Steam interface scale.** Window, fonts, buttons, icons and margins use *Interface scale* of Steam (`DesktopUIScale`, 0.5 to 2.0), limited so the window fits the screen height.
* **Larger launcher windows in Big Picture.** In Big Picture the scale depends on the screen height: 1.5 at 1080p, 3 at 4K.
* **Column widths in the settings can be changed with the mouse.** The tables of emulators, wrappers, frames and library backups resize the two neighbouring columns together, without a white gap in the header. The widths are saved in `config.ini` and restored.
* **Faster mirrors for the database of save paths.** The Ludusavi manifest is taken from jsDelivr, its Gcore mirror or GitHub, in the order of a speed test run at start (not more often than every 6 hours). A failed or slow mirror is replaced by the next one. The settings show the downloaded megabytes and the mirror used, and the diagnostics log records the update.
* **Delete from computer in the context menu.** While Shift is held, the *Remove from library* item changes its text to *Delete from computer*.

### Changed
* **The frames window opens with *No transparency* when a game has no frames.** Ordinary covers are shown so one can be made into a frame with *Area*. The choice of an own file opens only if the game has no covers at all. Covers that could not be checked are no longer counted as frames.
* **The dialog of the *Icon* slot opens in the folder of the game exe.**
* **`SCLauncher.exe` version is 57.** The launcher is rebuilt at the start of the program.

### Fixed
* **VR games were not marked with the new Steam `appinfo` format.** The data split into `appcache\appinfo\appinfo_*.vdf` files is read, and an empty result after a read error is not cached.
* **The database update could stay busy for ever.** The *Update* button is released after 4 minutes without an answer.
* **The shortcut icon was lost in Steam after a change of the exe** (another emulator, a merge of games), though the card still showed it.
* **The highlight of the favourites menu lagged at the right edge.**
* **Counters on the buttons of the main window appeared one after another.** They are now redrawn together.
* **The cross and the plus on the round buttons of the collection menus were off centre.**

---

## [2.4.9] - 2026-12-20

### Added
* **The core menu of RetroArch is grouped.** The menu under the RetroArch icon (right click or a click on the core text) lists companies (Sony, Sega, Nintendo ...), platforms without a company and single cores. A company with two cores or more is a submenu with all its cores in one list (*Platform (Core)*); a platform without a company that has several cores is a submenu of its cores; a single core stays a plain line with the full name. A platform such as *Philips CDi* or *Sharp X1* goes to the company whose name it starts with. The lists are sorted without case and culture rules, so *Quake II* is always before *Quake II (...)*. The chosen core is marked in the submenu and in its parent items.
* **A hint triangle after the core name.** The second line under the RetroArch icon ends with a small triangle (the same as the arrow of the favourite folders list) that shows the line can be clicked.
* **Window icon of the upscaler report.** The report window of the library has the *Libraries* icon in its title.

### Changed
* **Core submenus open in place.** A submenu starts at its own item and goes down to the bottom of the main menu, then grows up to its top, and never leaves the program window. The main menu is as high as the space from the top of the program window to the bottom of the RetroArch icon, its bottom edge is exactly at the icon, and the wheel scrolls it by 60 lines. The width and the scroll window are calculated in advance and are not measured again at every show (hundreds of cores gave a delay). A submenu item hidden by the scroll closes its open submenu.
* **Report of the library actions looks like the save detector.** The window of *update / restore upscalers* has a ring with an icon and the summary on top and an owner-draw list (game / result in colour / details) instead of a table: errors go first, the rest in the order of processing, a hint with the full text of a line, Ctrl+A selects all lines, Ctrl+C copies the selected ones (game, result and details through tabs). The window is 880 px wide, can be resized and has the OK button at the bottom right.
* **Upscalers are searched only for games added to the library.** The scan, the counters, the filter of the file panels, the flags in the context menu and the *not scanned yet* mark ignore games that are not in the library.
* **Lighter scan of upscalers.** The records of the disk cache younger than 72 hours are not checked again when the library opens (a full walk over the folders of all games kept an HDD at 100%); new games and old records are scanned as before, and a skipped record keeps its time. The scan uses 2 workers instead of up to 6, reads one list of `*.dll` per folder instead of asking the disk about every file name, and skips the folder of the program itself (the *Steam Commander* entry of the library is not a game).
* **Restore of upscalers cleans up.** After a successful return of the original files the `.sc_orig` backups are deleted and the game stays as it was; they are deleted too when the files already equal the originals. The next update makes a new backup.
* **Highlight of the favourites menu reaches the right edge.** The items are stretched over the whole width of the menu again after the show and after every change of its size, and the highlight of the selected item is drawn up to the right edge of the field (not under the scroll bar).
* **Arrows of submenus are white.** The default dark arrows were not seen on the dark menu; in menus with scroll the arrow is moved inside the highlight.
* **The frames submenu opens on hover.** In the frame menu the *Frames* submenu opens when the cursor is over its item and closes 0.3 s after the cursor goes to another item.
* **File panels C / D are aligned by pixel.** The path, search and filter fields, the frames and the lists are moved by 1-2 px to the same grid, the search row is 26 px high; the block with the toggle is 73 px high and the toggle is 36x19, so all gaps of the button column and up to the frames of the file panels are 8 px.

### Fixed
* **The *Original* flag of a game was not updated.** After an update or a restore of the upscalers the cached sign that a backup of the original exists is dropped, so the flag and the buttons of the library match the disk at once.
* **Flags of upscalers for games outside the library.** The context menu of the file panel no longer shows or counts the *Upscalers* / *Original* flags for items that are not added to the library.

---

## [2.4.8] - 2026-12-20

### Added
* **One diagnostics log for the whole program.** All earlier logs (launchers, settings, frames, animated frames, card layers, the SteamGridDB window, exe icons, library grid, card check, gamepad of `SCLauncher.exe` and the child process of the frames) now write into one file, `SteamCommander_diagnostics.log`, in the program data folder (`%AppData%\Steam Commander`, or `data` next to the program in the portable mode). A line is `date time [pid] [source] text`, every start is marked with *program start*. At about 2 MB the file is renamed to `.old` (the old `.old` is replaced), so the logs take 4 MB at most. The noisy sources (*Debug*, *SlotWv*, *Anim*) and the frame log are off by default.
* **File to pick in an archive: a field in the emulator profile.** To the right of *Extract archives*: *Ask on launch* (default) or *Best file (automatic)*. The regions *NTSC-U (USA)*, *PAL (Europe)*, *NTSC-J (Japan)* and *World* are not chosen but ordered with the ▲▼ arrows in the open list: the higher the region, the higher its priority for the best file (the arrows are grey while *Ask on launch* is chosen). The mode is used for newly added games and in the card until another file is chosen there. The profile window is wider for the lists.
* **Multi-disc mode in the emulator profile.** The checkbox *Multi-disc* has a list: *Create m3u* (default; the shortcut starts one m3u list, the *ROM* field keeps the first disc) or *Ask on launch* (the launcher menu asks for the disc, the other discs go as versions of the shortcut). The *File* field of the card has the item *One m3u (all discs)* to switch a game to the m3u mode; the card restores the multi-disc state of an already added game. Under the m3u of the merged versions the launch menu lists their discs one by one. A multi-disc game that is one m3u without versions counts as a linked game too (two discs or more): it has the chain icon and can be split into discs.
* **Remember choice in the launch menu.** The file menu of `SCLauncher.exe` has the checkbox *Remember my choice* (Space or X on a gamepad). In the *Ask on launch* mode the remembered file starts at once without the window; Shift at the launch shows the window again. The choice is stored in `SCLauncher_picks.ini` next to the launcher. The *File* field of the card shows the remembered file: another item replaces the memory, *Ask on launch* forgets it.
* **Gamepad: DirectInput, DualSense and DualShock, glyph hints.** The file menu reads XInput, DirectInput and HID (DualSense, DualShock) gamepads. The hints and the buttons show the glyphs of the device that was used last: coloured circles A / B / X for Xbox, a white circle with Cross / Circle / Square for PlayStation and DirectInput; a move of the mouse or a key brings the keyboard hints back. Buttons held when the window opens (the A that started the game) are ignored until they are released.
* **Gamepad control in the unpacking window of `SCLauncher.exe`.** The *Cancel* button of the archive unpacking window follows the input device like the file menu: grey *Cancel* without a gamepad, *B Cancel* with the glyph after a gamepad button is pressed. B / Circle and Back / Share (Create) cancel the unpacking, Escape and a click work as before.
* **Message window in the style of Steam.** A failed start of a ROM from an archive (the archive is damaged or its format is not supported) is shown by `SCLauncher.exe` in a window like the file menu, in the language of `config.ini`, and not by a system message box. The window closes when Steam asks to stop the game.
* **Cancel of a game move.** The *Cancel* button works while games are moved to another drive: the copy stops, the unfinished copy is removed, the original files are not touched, the games that were not started are skipped, and the status line shows *Moved: N of M*. Once the source folder starts to be deleted the move cannot be cancelled.
* **`SCLauncher.exe` is restored at the start.** If the file is gone but Steam shortcuts lead to it, the program builds it again in the background; it is also rebuilt when the launcher version changes (launcher version 53). An old file busy with a running game stays until the game is closed.
* **Click on the core text opens the core menu.** A click on the second line under the RetroArch icon (the core name) opens the core menu, like the right button.
* **Window icon of a ROM card.** The icon of the card window is the icon of the game (slot *Icon*), or the icon of the chosen emulator if the game has none.
* **Full path of the exe in the card.** The tooltip of the *Launch* field shows the full path, while the field shows the path relative to the game folder.

### Changed
* **Backups of the library are one `.zip`.** A backup now holds `shortcuts.vdf`, `localconfig.vdf` and `cloud-storage-namespace-1.json` (shortcuts and collections) of the Steam profile: `steam_<id>_<date>.zip` by hand and `auto_steam_<id>_<date>.zip` automatically. Restoring closes Steam, replaces the files and starts Steam again. The old `shortcuts_*.vdf.bak` copies stay in the list and are restored as before. The settings section is called *Library backups*.
* **Buttons of the launcher windows look like in Steam.** The main button of the file menu (*Launch*) and of the message window (*OK*) is blue like *Confirm* in the Steam dialogs: a horizontal gradient without a frame, lighter on hover. The grey *Cancel* is unchanged. The checkbox *Remember my choice* is blue too.
* **Small icons are smoothed.** Pictures up to 64 px (for example an exe icon 16x16 or 32x32) were enlarged without smoothing and showed square pixels. They are now drawn with high quality smoothing in the icon slot of the card, in the thumbnails and the full preview of the SteamGridDB window and in the preview of a card slot (the *eye* button). Larger pictures and the 1:1 icons on buttons are unchanged.
* **Icons of the SteamGridDB window and of exe files are sharper.** The icon tiles take the original instead of the server thumbnail (it turned a 16x16 icon into a blur). An icon taken from an exe uses the largest frame the file really has (16 / 32 / 48 ...); asking for 256x256 made Windows stretch a small frame with smoothing.
* **The settings lists have one width.** *Interface language*, *Game language* and *Open at startup* are of the same width.
* **The gamepad code of `SCLauncher.exe` is shared.** XInput, DirectInput, DualSense / DualShock reading, the detection of the input kind and the glyphs are in one base class used by the file menu and the unpacking window; the file menu itself works as before.

### Fixed
* **Discs and versions were not found for some shortcuts.** The launch options of `SCLauncher.exe` contain escaped quotes (`--args "... \"{rom}\""`) that broke the pairing of quotes, so the paths after them (discs, versions of a game) were not found and such files had no link icon in the panels.
* **Discs of a game added in the same batch.** The discs that are already inside the m3u of a game added in the batch (CD2, CD3 after CD1) no longer open cards of their own.
* **Number of versions in a merge.** The confirmation counts and lists all ROM versions of the final game, also those that were already merged inside the shortcuts being joined, with the main file first; it counted shortcuts before.
* **The wide bottom button of the card.** It stuck out by 4 px on the right; the card fields and buttons are aligned to the same pixel as the neighbours.

---

## [2.4.7] - 2026-12-12

### Added
* **Merging versions of a ROM game into one.** Several already added ROM entries of one game (the same game name, any region or revision, one emulator) can be merged into a single Steam shortcut: the file panels have the item *Merge into one game (N ROMs)* in the context menu, the library window has the same item in the tile menu, and the main window turns the *Add games* button into *Merge into one game* when there is nothing to add and the marked rows are versions of one game. The best entry (USA, original dump) becomes the main one and the other ROMs go into its launch menu (`--also`); the other shortcuts are removed from the Steam library, files on the disk are not touched, covers and the SteamGridDB id of the main entry are kept. A confirmation is always asked. Multi-disc games (`.m3u`) can be merged too, each playlist is one version.
* **Splitting a merged game.** *Split into separate games (N ROMs)* in the same menus (and the chain-break icon on the buttons) returns one shortcut per ROM; covers and the icon are copied, Steam collections of the new shortcuts have to be set again. If only some versions are marked, only they are detached and the rest stay merged.
* **Link icon for merged ROMs.** A merged game has a chain icon in the file panels (before the name, with a tooltip that lists the other versions) and on the tiles of the library window (before the ROM badge). Selecting one version softly highlights the other rows of the group. New buttons *Merge / Split* with the same chain icons stand to the left of the trash button in the library window and in the main window.
* **Launch menu with the ROM files.** When a game with several files (an archive with many ROMs or a merged game) is started, `SCLauncher.exe` shows a file menu in the style of Steam windows: dark scroll bar, rounded corners, Steam font, green *Launch* button, control with the mouse, the keyboard or an XInput gamepad. The order and the filter of the files are the same as in the card; the file chosen in the card is highlighted. Files with the same name from different sources are signed with the source. The menu takes the language from `config.ini`.
* **Item *Ask on launch* in the *File* field of the card.** It is the first item when there are several files; any other item starts the file at once without the menu (`--entry "?"` is stored for the first one). The field shows the files of the main ROM and of all versions in one list, a game with one file shows it read-only, a multi-disc game shows the discs in order.
* **Filter *VR only*.** A condition of the panel filter and of the library filter (`col:__vr`), put right under *With upscaler libraries*, with the headset icon without a dark plate. It works with the other conditions by AND, with a chosen collection it leaves the VR games of that collection, and in the panels it looks at games that are in the library only.
* **Filter *Merged*** (library window and file panels): leaves only the games merged from several ROM versions.
* **Collections as a filter in the main window.** With no game marked, a click on a collection name in the collection list puts it into the filter (a square before the name) and both panels keep only the games of the marked collections; folders and files that are not in the library do not pass, *Uncategorized* works as in the library (no collection except *Hidden*). The items *Hide all* / *Show all* under *Create collection…* have the same icons as in the panel filter.
* **Button *Delete* in the save backup window.** It removes the selected backups after a confirmation (it cannot be undone).
* **Message for an empty collection** in the library window: *There are no games in this collection.*

### Improved
* **Removal of a version from a merged game.** Removing marked versions takes only them from the shortcut and keeps the others in the library (one version left becomes an ordinary game); the whole shortcut is removed only when all its versions are marked. The confirmation tells about it. The folder of a version that stays is never deleted with Shift.
* **Safer removal from the disk (Shift).** The folder to delete is the one remembered when the game was added (`game_folders.json`), the wrapper `--dir` or the root of the panel; the `StartDir` of a shortcut is not taken as the game folder (it can point to `Binaries\Win64`). When there is no reliable folder the files are not deleted.
* **The filter menu of the file panels fits the window.** Its height is limited by the bottom edge of the panel; if the items do not fit it is scrolled by the wheel, the arrows ▲ ▼ and the scroll thumb, the header and the block *Hide all* / *Show all* stay pinned, and after the scroll bar appears the menu is returned to the right edge of its button and does not go outside the screen.
* **The first opening of the filter is instant.** The list of launchers is taken from the snapshot of the background library warm-up and the filter renderer is compiled in advance, step by step on a timer, so the first click no longer scans Epic, GOG, Ubisoft, EA, Battle.net and Xbox in the interface thread.
* **Drop-down lists of the card open to the left** from the right edge of the field (*Core*, *File*), so a long list does not go outside the window.
* **The list of the linked rows stays fresh.** The shortcuts are watched by the write time of `shortcuts.vdf`, so after adding, removing, merging or splitting games the icons are right without a restart (new entries used to get the icon by the paths of an already deleted merge). A folder with discs shared by different games gets no icon.
* **Multi-disc games.** Other discs of the game are found in the folder of the disc (for a card opened by one file such as `... CD1.cdi`) and go into the `.m3u`; the disc label without brackets (`Game_CD2 (USA)`, `Shenmue (KUDOS) CD1`) is recognised, a tail like *(Leon)* / *(Claire)* or `CD1 Leon` is a scenario tag and does not make the discs different games; discs in `Disc1\`, `Disc2\` subfolders are signed by the game folder. The `.m3u` made earlier by the program is shown as the first (chosen) item and the discs stay in the list; discs already put into the `.m3u` of a game from the same batch are not added again. The `.cdi` images are accepted in the disc file dialog.
* **A merged game opens the same from any of its cards.** The *File* list is the same in all cards of the game and sorted by name; a card opened by a version file or by a disc folder puts the real main ROM into the versions and does not show the opened file twice; the saved choice of the file is restored.
* **The icon of a shortcut survives a change of the exe.** Before the fields are changed (a merge becomes one version, an emulator swap) the current icon is pinned in `config\grid` and in the `icon` field, so Steam does not lose it.
* **Swapping the emulator keeps the versions.** The versions (`--also`) of a game go to the new emulator together with it.
* **The rows of the file panels have one plain background** (no alternating stripes), the same colour as the empty place under the list.
* **The window of the ROM card has no overlapping controls.** The right column (*Core*, *File*, the multi-disc check box) is aligned to one edge, *File* starts to the right of the folder button and the green *Launch* button, and the multi-disc line stands on the *Parameters* row.

### Fixed
* **After the last game was moved out of *Uncategorized*** the library window showed an empty grid; now it returns to the last used view (*All collections* or *Group by collections*).
* **Not clear which panel is short of space.** The message *Cannot move* now names the panel where the space is missing, for example *Short by 128.25 GB (panel: Left (C:))*; it is translated into all languages of the program.

### Changed
* The item *Added to library* of the panel filter is now *In Steam library*.
* The button *Return* of the save backup window is now *Restore*.
* Application version is now 2.4.7.

---

## [2.4.6] - 2026-12-08

### Added
* **Filter button on the file panels.** Each panel has a filter button to the right of the search field (the same three-bar icon as in the library window). The menu *Show games* has the groups *Steam*, *Non-Steam*, *ROM*, *Wrappers*, *Launchers* and *Frames* with the number of games, child items for single emulators, wrappers, launchers and frame sets (they follow their parent like in the library), and the conditions *Added to library*, *With upscaler libraries* and *Hide incompatible files*, plus *Hide all* / *Show all*. Every panel keeps its own filter. A group is shown in the menu only if the panel has games of it (or it is switched off, so it can always be switched back on). The button lights up (blue frame, green icon, like a set star) while the filter differs from the default.
* **Filter *Frames* in the library window.** A game whose cover carries a frame from a frame set is counted in the group *Frames* and in its own set (*frame:set*); the menu shows the number of games for every set and *Undetected* for a frame whose set is not found. Sets that no longer have games (the set was deleted, the frame was taken off) are cleaned out of the switched-off keys, so the filter does not stay active without a visible reason.
* **Stop button in the game card.** After a game is started from the card, the green *Play* button turns into a red *Stop* button with a white square, like in Steam. The program watches the game process (or the processes that run from the game folder) and returns the button when the game is closed; the folder of a drive root is never used for the search. Stopping the game ends its processes. The text *Stop game* is translated.
* **Progress of the removal from the library.** Removing games shows a progress bar and a status line (*Removing from library: N of M*) in the library window, and the total bar of the main window together with the header in the main window. With Shift (removal from the disk) the shortcuts and covers take the first quarter of the bar and the game folders the rest.
* **The library window remembers that it was maximized.** The state is saved in `config.ini` (`libMaximized`) and restored when the library starts at program startup (*Open at startup*); a library opened from the file panels is always windowed.
* **Combined *Apply* button shows the icons of all its parts.** When one button applies several actions at once (emulator / wrapper, frames, collections), the icons of these buttons are drawn before the text.
* **Message for an empty mode.** If no game fits the selected mode, the list says *No games match the selected mode* instead of the empty search text.

### Improved
* **Rows that a mode cannot use are grey, not hidden.** In the add mode, the remove mode, the upscaler and the save modes (and in *ROMs* for files that do not fit the emulator) such rows stay on their places, grey and without a checkbox; the sort order is kept. The main mode shows all files too: what cannot be added as an ordinary game (not exe / bat / cmd / com / lnk, for example a ROM) is grey and can only be added through *ROMs* after an emulator is chosen. Games that are already in the library stay available in every mode (they can be ticked, moved, removed, get collections and frames). The context menu of a grey file is shown only for a game that is already added.
* **The scroll position is kept.** Rebuilding a list (a change of mode, columns, upscalers, saves, add / remove) no longer scrolls the window to the selected game: the top row is remembered and returned. Only sorting by a header and the search keep the old behaviour.
* **The modes push each other out in a consistent way.** Choosing frames, collections, upscalers, saves, *ROMs* or *Wrappers* switches the remove mode off; a selected but not applied collection or frame blocks upscalers and saves until the selection is cleared or *Refresh* is pressed; the *ROMs* / *Wrappers* buttons are blocked while the remove mode is on. The transfer of games works in *ROMs* and *Wrappers* and is not available in the other modes. The columns of the panels after leaving a mode come back in one place (emulator / wrapper, upscalers or size / date).
* **The column *Original* shows the backup of FSR / XeSS.** In the mode *Restore libraries* a game that has no DLSS but has a backup of another upscaler (`amd_fidelityfx_dx12.dll.sc_orig`, `libxess.dll.sc_orig` and so on) shows *FSR v...* / *XeSS v...* from the backup instead of *Missing*.
* **The filter *With upscaler libraries* of the panel finds games gradually:** rows appear while the background search goes on. The same text without *Only* is used in the library window; both menus have a small upscaler icon before it, and the item *Added to library* is placed above it.
* **Much faster removal of many games.** The fields of every shortcut are read once and kept by `appid`, the `grid` folder of every profile is walked once, and the entries of the library are looked up by AppId (with 500 games it was hundreds of thousands of checks and the window looked frozen).
* **A confirmation for a mass removal.** A removal of two or more games from the library (files on the disk are not touched) asks for confirmation, because it closes and restarts Steam; one game is still removed at once. The full removal from the disk (Shift) always asks, with the red icon.
* **Search of covers for ROMs.** Dump tags in file names (`(U)`, `(USA)`, `(En,Fr)`, `(Rev A)`, `[!]`, `[h1]`...) are cut from the SteamGridDB query, meaningful brackets (`(Out of this World)`) stay; `Jungle Book, The` becomes `The Jungle Book`; the query goes in several variants (without tags, without any brackets, the main title without a subtitle) and the answers of all variants are collected instead of taking the first one, even an empty or a bad one. Steam entries are put first, and the exact match gets small bonuses (Steam, verified, no underscore), so a user duplicate without covers is not the first any more. The bonus for a title that contains another one is no longer flat, so a short entry like *Ariel* does not get it in full.
* **ROMs are chosen automatically only when it is sure.** A ROM chosen as a concrete file with a single candidate does not need a decision in the card; for a ROM only a reliable match (the words of the title and the number of the part) is taken, otherwise the card opens for a manual choice. Words like *(Beta)*, *(Proto)*, *(Demo)* only exclude a file from the automatic choice inside a folder.
* **Save search finds more places.** Folders of the kind `AppData\Local\Microsoft\...` (saves of Gears of War: E-Day and others) are looked at, and GUID folders such as `Roaming\.1911\<GUID>\Dirt5` are entered one level deeper.
* **The launch from the save detector matches the green button of the card.** The detector takes the live launch values of the card instead of the saved record.
* **Dragging the scroll thumb is smooth** in lists with thousands of files: the thumb follows the cursor at once and the list is scrolled by a 15 ms timer with the last position instead of a queue of slow repaints.
* **The clear button of the search field** is a little farther from the right edge, so it does not touch the filter button.

### Fixed
* **The column *Original* said *Missing* although the backup was in the folder.** For a game with no DLSS only the backup of `nvngx_dlss.dll` was read; the backups of the other upscalers were seen (the flag *has backup*) but their version was not shown (see *Improved*).
* **The checkbox of a grey row** has a muted frame and the name a muted colour, so a row that cannot be ticked is not mistaken for a normal one.

### Changed
* The item *All files* of the panel filter is now *Hide incompatible files* with a crossed-out eye icon (the same as the collection *Hidden*): the tick **hides** the files that do not fit, the default is no tick. The names *With upscaler libraries* (without *Only*) and *Added to library* are translated into all languages of the program, like the other new texts (*Stop game*, removal progress, *Frames*, *No games match the selected mode*).
* Application version is now 2.4.6.

---

## [2.4.5] - 2026-12-06

### Added
* **Remove mode in the main window.** A click on the trash button between the panels, when no game is marked, turns on the remove mode: the panels keep only the games of the Steam library that the trash can remove (games that are not in the library and licensed Steam games are hidden), and the bottom button becomes *Remove from library (N)* with a trash icon. If games are marked before the click, they are removed at once, as before. The mode is switched off by a second click on the trash, by choosing upscalers or saves, by the add mode, by *ROMs* / *Wrappers*, by *Refresh* and when the removal is finished. The add mode and the remove mode push each other out.
* **One results window for the save search.** The mass search and the search for one game use the same window: a summary on top, then all games; a game with found folders opens as a list with checkboxes (the checkbox of the game name toggles all its folders). Double click opens a folder, there is a pinned *Expand all / Collapse all* row, game icons, a column showing how the folder was found (Ludusavi, heuristics, game tracking, manually added) and the modified date. *Accept* remembers the ticked folders, *Skip all* remembers nothing. Games that have nothing to choose (already defined, not found, error) are shown as a row with the status.
* **Tracking of the game launch inside the results window.** The button *Launch game* starts the tracking in the same window, there are no separate windows any more; the second click (*Finish*) sums it up, *Cancel* stops only the tracking. Folders found by tracking come without a tick. Folders can be added by hand (*Add*) and folders found by tracking or added by hand can be removed from the list (files on the disk are not touched).
* **Startup option *Last opened*.** The list *Open at startup* in the settings has a new value, *Last opened*, and it is the default: the program opens the file panels or the library window, whichever was open when it was closed (`startupLastView` in the settings file).
* **Live taskbar preview.** While the library is open, the preview of the program button shows the library window itself instead of an old snapshot of the hidden main window. A window that has its own taskbar button (for example the game card) is not duplicated in this preview.
* **Window icons of the managers.** The windows of emulators, wrappers and cover frames get the same glyph as the button that opens them in the library window.
* **Parent icon on the swap button.** The bottom button *Change emulator / wrapper* draws the icon of the *ROMs* / *Wrappers* mode (gamepad / circle in a square) before the icon of the emulator or wrapper itself.

### Improved
* **Save search is stricter about sequels.** Folders whose keys differ by a number or a Roman numeral (`beholder` / `beholder3`, `baldursgate` / `baldursgate3`, `...` / `...ii`) are no longer counted as similar by name, so the saves of another part of a game do not get into this one.
* **Rejected folders are remembered.** Folders that were found earlier and rejected by the user stay unticked the next time; new folders come ticked.
* **One folder found is shown, not written silently.** Even when only one place with saves is found, it goes to the results window, where the extra ticks can be removed; only the ticked ones are remembered.
* **The add button stays green until the whole procedure ends** (cards, batch), including its frame, not only while the first card is open.
* **Popup menus do not let the first click through.** The first click outside a menu (collections, frames, game context menus, picker menus) only closes it and does not reach the item under the cursor. The protection also works over WebView2 areas (hero preview, library grid), where ordinary message filters do not see the click; it lasts 0.7 s after the menu is closed or an item is chosen.
* **Lists are not narrower than their button** (sort menu, pick menus).
* **A menu with *Apply* and one game** in the library window behaves as a single choice.
* **Button icons.** The *Update upscalers* icon is two circular arrows with a gear inside (the same arrows as *Restore*), a recoloured image with a separate variant for small buttons. The sizes of the icons of the bottom buttons (frames, collections, libraries, saves, scan, backup, restore, plus) are made equal to the icons in the library window; icons are centred by the button height; the frames icon is the same as the cover frames button.

### Fixed
* **The mouse wheel changed settings by accident.** The wheel over a closed drop-down list (language, startup, Steam profile, region, Steam restart, game language) no longer switches the value.
* **Minimizing from the taskbar.** A repeated click on the program button minimizes the library together with the settings that were opened over it (both go away and come back together); a maximized window is hidden by transparency instead of being moved off the screen, and the owner window stays unlocked, so the repeated click reaches it.
* **A focus frame around a row** appeared in the folder list after a folder was opened in Explorer; it is switched off.
* **A confirmation on every removal.** A plain removal from the library (files on the disk are not touched) is done at once; the question with the red icon is asked only for the full removal from the disk (Shift).

### Changed
* New texts (remove mode, save results window, *Last opened*) are translated into all languages of the program.
* Application version is now 2.4.5.

---

## [2.4.3] - 2026-12-05

### Added
* **Status *No saves yet* in the save scan.** If a game is known to the Ludusavi database but there are no save files on the disk yet (the game has not been run), the *Presence* column shows a grey *No saves* instead of *Not found*. The same status is counted in the scan report (a separate line *No saves: N*), sorts between *Unchanged* and *Not found*, and is kept in the cache of the row flags. The texts are translated into all languages of the program.
* **Animated covers in the full-size preview are played by WebView2.** Animated WebP and APNG in the preview window (eye / right click) are played by the browser layer, like in the picker window, instead of frame-by-frame decoding with `anim_dump`. If WebView2 is not available or does not load the file, the window switches to the previous way by itself. The switch is `$script:PreviewWebAnimEnabled`.
* **Animated covers in the slots of the game card are played by WebView2.** The vertical and horizontal covers, the icon and the Hero without a logo (WebP / APNG / GIF) are played by a WebView2 layer over the slot; static pictures of the slots go through the same layer. Left and right clicks on the layer are passed to the slot, so choosing and viewing work as before. The layer of a slot is hidden and reused when the cover is changed, so the browser core does not start again and the pause on changing the picture is gone. If the browser does not load the file in 15 s or fails, the previous way is used. The switches are `$script:SlotWebAnimEnabled`, `$script:SlotWebStaticEnabled` and `$script:SlotWebAnimHeroEnabled`.
* **Hero with a logo is drawn by a WebView2 page.** The page gets the scene (background rectangle, blurred top and bottom, logo rectangle, marks of the positions) and sends the mouse back with the coordinates of the slot, so dragging the logo, the wheel, choosing the background / logo and the preview by the right button work with the same handlers.
* **Thumbnail first in the SteamGridDB picker.** A template or a cover chosen in the picker is put into the slot at once as a small thumbnail (a PNG thumbnail when there is one, a WebM thumbnail for animated covers); the full file is downloaded later, when the game is saved, when the cover is viewed (eye / right click) or when a frame is chosen or its area is set. If the full file cannot be downloaded, the message *Could not download the template.* is shown (the card is not saved with a thumbnail by mistake).
* **Spinner while a frame is applied.** The work with a frame on a static cover is done in the main thread, so a spinner is shown over the preview for that time. The arc keeps turning while the first frame of an animated WebP is being prepared.

### Improved
* **Frames on the vertical and horizontal covers appear together.** Frame builds on animated covers run in two processes at once (`$script:FramedAnimMaxParallel`), every build has its own job script, and ready covers wait for the rest of their group and are shown all at once. A first frame of an animated WebP is cached (the same cover is shown again without `anim_dump`).
* **Faster opening of the card of an added game.** Static covers of a saved game are shown by the usual picture box, without the browser layer; animated ones work as before.
* **The preview window opens at once** when the slot holds only a thumbnail: the thumbnail and the spinner are shown, the original is downloaded inside the window.
* **Language switch in the settings is more reliable.** The live translation looks for the old text only among the keys that the settings window really used, so the lines of other windows with the same text do not make the match ambiguous; if a label stayed in a language that is not the previous one (after a failed translation), a fallback map "text in any language -> new" is used.
* **The library window has the same title and icon as the main window** (program name with the version and the program icon) instead of the Steam icon and the separate title.

### Fixed
* **The *Presence* column cut the text** (*No saves...*) in the save scan mode: the width of the merged column was counted only for *Found*, *Not found* and *No backup*. The text *No saves* is counted now too, so the column is as wide as the longest value and the rest goes to the *Name* column.
* **A dark square around the logo spinner over an animated Hero.** WinForms draws a transparent layer over WebView2 / frames as a hole. The spinner is an opaque layer now, cut to the ring itself by a region.
* **A click on an animated slot did not reach the slot handler.** Left click on the browser layer calls the same handler as the click on the slot (the slot keeps it as `ClickAction`).

### Changed
* The log of the SteamGridDB picker window (`webview2\wv2.log`) and the log of the slot layers are switched off (the functions are left empty).
* Application version is now 2.4.3.

---

## [2.4.2] - 2026-12-03

### Added
* **Game language in the game card.** A square button with the two letters of the current language (EN, RU, ...) stands in the *Launch* row under the collections button. The language is read from the emulator config next to the game; the tooltip shows the source (Goldberg, gbe_fork, CODEX / RUNE, SKIDROW, ALI213, 3DM, SmartSteamEmu, FLT, DARKSiDERS, OnlineFix, TENOKE, Uplay R2, Epic, Battle.net and others) and, if the game has copies of the config (for example a crack copy in `_crack`), their number. A click opens the list of languages; the language is written when the game is added or saved. The same language is written to the copies of the config, so it is not lost if a copy is put back. Before the first change of an existing file a copy `<name>.sc_backup` is made once. The button is in every card of an ordinary game, including the cards of batch adding; it is not shown for ROMs.
* **Search of the config.** The folder of the EXE and the folders above it up to the game folder are checked first; if nothing is found, the subfolders of the game are searched (including the deep Unreal Engine folders such as `Engine\Binaries\ThirdParty\Steamworks`) with a limit on time and on the number of folders. If no config is found, the button shows a dash and the menu offers *Choose config file...* (the file can be picked by hand; it becomes the only source) and *Show config file* (opens Explorer).
* **Language of licensed Steam games.** For a purchased game the language is read from and written to the `UserConfig` block of `appmanifest_<AppId>.acf` (the source is *Steam*). Steam rewrites the manifest while it runs, so it is closed for the time of writing and started again after the card is closed; the tooltip warns about it.
* **Settings: *Game language*.** A new row between the *EXE* and *API keys* blocks: the checkbox *Change when adding* and the list of languages (30 languages; the list is available only when the checkbox is on). When the option is on, a newly added game gets the chosen language in the emulator config; if the list was not touched, the interface language of the program is used. When the interface language is changed in the settings, the game language follows it (it can be changed by hand afterwards). Already added games are not affected. A language chosen by hand in the card of a new game is more important than this setting.
* **Player name from the Steam profile.** With *Change when adding* on, the player name in the emulator configs (`UserName`, `PlayerName`, `user`, ...) is replaced with the name of the Steam profile chosen in the settings. Only an existing key is changed, no new lines are added, Goldberg is skipped. The name is also replaced when the language of an already added game is changed by hand in the card.
* **Spinner of the logo in the cover picker.** In the *Hero + logo* layout the logo slot is hidden, so its loading spinner was not seen. It is now a transparent layer over the Hero preview, at the place where the logo will be (half the size of the cover spinner, mouse clicks pass through it), and it follows the position and the scale of the logo while it is loading.
* **Caption of system dialogs.** The file/folder pickers and message boxes (window class `#32770`) get the colour of the program title bar instead of the system accent colour. The caption is painted again while the dialog is open, because the dialog repaints it itself after it is shown.

### Improved
* **The interface language is switched in the settings at once.** A choice in the language list translates the settings window and the main window immediately; *Cancel* or closing without saving returns the previous language.
* **Settings opened from the library.** If the library is in the normal (not maximized) state, the settings open instead of it, exactly in its place, and the library comes back when they are closed. If the library is maximized, the settings open as a separate window over it and the cross closes only the settings, without saving.
* **Left block of the settings fields is laid out by the labels.** The left edge of the fields is taken from the longest label among all interface languages (custom `.lang` files too), the right edge is the edge of the left column, so the labels do not run onto the fields in any language and the buttons are pressed to the edge.
* **Faster opening of the settings.** The slim manifest is not downloaded again while the cache is younger than 6 hours. The timeouts of the request are 15 s, the manifest is read in blocks with a total limit of 40 s and with a check of cancelling.
* **Animated covers of SteamGridDB** are recognised by the WebM thumbnail that the site gives for animated variants, even when the file itself is an APNG with the `.png` address.

### Fixed
* **The colour of the title bar was wrong.** The colour was assembled with shifts over `[byte]` and only the red channel was left; it is converted with `ColorTranslator` now.
* **The program could hang in memory after the window was closed.** `Dispose()` of a running runspace waited for a network or disk call to return, so the process stayed alive and the mutex of the single instance was not released. The pipeline is stopped with `BeginStop`, and the process is ended by force after everything is saved.
* **Closing the settings could freeze** while the manifest was being downloaded on a slow channel.

### Changed
* Application version is now 2.4.2.

---

## [2.4.1] - 2026-12-01

### Added
* **Creating a collection right in the row of the collections menu.** The row *Create collection...* in the collections menu (library window and the collection editor of the main window) turns into an empty input field, like the pencil of an ordinary row. *Enter* creates the collection (in the main window the name goes to the queue of pending changes), *Esc* and the white cross cancel. The green plus stays on the right of the field and works as *Enter*, so the collection can be created with the mouse. The menu does not close on the click on the row and does not flicker while the name is typed. The old name window remains as a fallback if the field could not be started (for example, when the row is pressed from the keyboard).
* **The *Editor* tile in the emulator / wrapper picker window.** The last tile of the window opens the same emulators / wrappers editor as in the library window (the outline pencil icon follows the theme colour and turns to the accent colour under the cursor). The chosen emulator or wrapper is not changed; after the editor is closed the panels and the buttons are updated if the *ROMs* / *Wrappers* mode is on. The picker window now opens even when the list is empty, with the *Editor* tile alone, so the first emulator or wrapper can be added at once; before, the user got the message that there is nothing to choose. The tile name is translated into all languages of the program.

### Improved
* **Open menus close when the window under them changes.** A drop-down menu is closed at once if the window that it was opened in changes its size, position or state (for example, on leaving the full-screen mode). The watcher of the menus works with a 100 ms step (it was 250 ms) and keeps the same delay for switching to another program.
* **The menu is closed before the grid of the library window is rebuilt.** The rebuild takes up to a second, and the menu used to hang in the old place all that time.
* **The size of a collections menu is fixed while a name is being edited.** The recalculation of the size because of the input field made the menu flicker and changed its height. The field has the height of the row now and keeps its margins.
* **The *Restart Steam* button of the library window** stands in a panel exactly the size of the button, 12 px above the bottom edge of the window. The strip with the background is gone, so the tiles are seen around the button.

### Fixed
* **The *Wrapper* field in the game card was covered and looked empty.** The label with the collections of the game (the line of the card parameters) lay in the same place on the right as the wrapper field, on top of it, so the field showed neither the name nor the arrow and did not react to the mouse. The label is removed from the card; the collections are still shown by the tooltip of the collections button next to the App ID.
* **A click on the row that returns after the cross was pressed started the editing again.** The time in which the release of the mouse button over the row is ignored is longer now (1.5 s instead of 0.6 s), and a real press on the row cancels this protection at once.
* **A row of the collections menu that is being edited could be shown again** by the menu while the field was open. It stays hidden until the editing ends.
* **A menu that was closed by the watcher could be kept open by the handlers of closing.** A forced close (a changed window, a rebuild of the grid) is no longer cancelled by them.

### Changed
* The line with the collections is removed from the parameters row of the game card.
* Application version is now 2.4.1.

---

## [2.4.0] - 2026-12-01

### Added
* **Renaming a collection right in the title in the library window.** Every ordinary collection header of the browser grid (not *Favorites*, *Hidden* and *VR*) has a pencil on the right of the name. A click on it turns the name into an input field with a cross: *Enter* or leaving the field saves, *Esc* and the cross close the field without changes. The header shows the new name at once (dimmed) and returns the old one if the rename did not happen (cancel, error, duplicate name). While the page sends the name, the window of the name is not shown; the rename itself is done by the same code as before, so the questions about closing Steam and about a duplicate name stay. The rename is not started while an upscaler update, restore, saves or import is running.
* **Header of a single selected collection.** When one collection is chosen with the *Collections* button, its header (name, pencil, counter and line, as in Steam) stands at the top of the list, also for an empty collection. It has no collapse button.
* **Headers of empty collections in the grouped view.** An empty user collection now gets a header with the counter *(0)* in the *Group by collections* view (not while a search is active), so a collection that has just been created is visible and can be renamed.
* **Renaming a collection right in the row of the collections menu.** The pencil of a row in the collections menu (library window and the collection editor of the main window) turns the row into an input field with a white cross in place of the pencil. *Enter* saves (in the main window the name goes to the queue of pending changes), *Esc* and the cross cancel. A click on another row cancels the editing. The old name window remains as a fallback if the field could not be started.
* **Frames for licensed Steam games.** The frame buttons of the main window, the library window and the context menu now work with purchased Steam games too, not only with non-Steam shortcuts. A licensed game that has no cover of its own in `config\grid` gets the cover that Steam shows (from its library cache) put into `grid` first, and then everything works as for shortcuts. A selection of only licensed games no longer says *nothing to do*.
* **Launcher tabs are always shown.** The tabs of all supported launchers (Epic, GOG, Ubisoft, EA, Battle.net, Xbox) are visible even when the launcher is not found and has no games. The empty tab shows a message in the centre of the window with the launcher icon above it; the size of the text and the icon grows with the window.

### Improved
* **Tabs of the library window are drawn like the tabs of the settings** (*Emulators / Wrappers / Frames*): straight corners, all tabs of the same width and together as wide as the grid, a common border between neighbours, the active tab has the colour of the grid and no line under it, inactive ones are darker and lower, the hover colour is the same as in the settings. A name that does not fit is shortened with an ellipsis. The tab strip reaches the grid without a gap (44 px high).
* **The tiles of the library grid use the whole width of the window.** The rest of the width that cannot hold one more column is divided evenly between the tiles as a side margin, so there are no empty stripes at the sides. The grid is also a little wider and higher (the margins of the window around it are smaller).
* **The row *Collapse all / Expand all* stays at the top while the list is scrolled.** The tiles go under it; the row is drawn on the background colour and moved a little to the right.
* **The collections menu does not close on the click on the pencil** and does not close by itself right after the cross is clicked (the release of the mouse button and the change of focus used to close it). While a name is being edited, *Esc* only cancels the editing, and a change of focus inside the program does not close the menu.
* **The menu closes when the user switches to another window** while a name is being edited, so it does not stay on top of other programs.
* **Letters typed in the name field go to the field.** The quick jump by the first letter of the long menu (`SCMenuWheel11`) no longer takes the key presses while the row is edited.
* **The click on the pencil of a collections menu row is recognised by the real position of the cursor** at the moment of the click, not by the coordinates of the item event (they may differ inside a drop-down menu), so a click on the pencil does not fall through to the ordinary choice of the collection.

### Fixed
* **The card of a licensed game did not see the frame mark.** The marks of frames in `framed.json` lie under the App ID of the game, but the card had no id for a licensed game, so it showed the cover with the frame as an ordinary one: the choice of the frame was not marked and a new frame would be put over the old one. The card now takes the App ID of the game.
* **A click that came right after the cross was pressed worked as a click on the pencil.** The release of the button over the row that comes back (where the pencil is) is ignored for a short time.
* **A row that is being edited could appear again** when the menu scrolled. It stays hidden until the editing is finished.
* **After a name was edited in a collections menu and cancelled with the cross, the menu stopped closing by a click outside.** The input field inside the menu takes the menu mode away from it, so after the field was removed a click on the window did not close the menu and it stayed over other windows for a while. After the editing ends, the menu (in the library window and in the collection editor of the main window) is now watched: a mouse button pressed outside it and its open submenus closes it.
* **An open menu stayed on top of all windows.** When the user switched to another program while a menu of the program was open (the library window with the WebView2 grid, the main window), WinForms did not get the change of the active application and the menu stayed over the other windows. Every drop-down menu with the program renderer is now watched: if the foreground window does not belong to the program for about half a second, all open menus are closed. The watching starts at the first redraw of a menu, so it covers all menus of the program.

### Changed
* Application version is now 2.4.0.

---

## [2.3.9] - 2026-11-29

### Added
* **Add mode in the main window.** With no new game checked, the *+* button between the panels is enabled and switches the add mode on: the panels hide every game that is already in the Steam library, and the bottom button becomes *Add to library*. Collections and frames are chosen as usual and apply to the checked new games. A second click on *+*, choosing upscalers or saves, *Refresh* and the end of the adding switch the mode off.
* **Upscaler and saves modes hide the rows that have nothing to do.** In the *Update* / *Restore* upscaler modes the panels keep only the games that have libraries / originals; in the *Backup* / *Restore* saves modes only the games from the Steam library that have found saves / a backup. The *Search* mode of saves hides nothing. The counting runs in the background: a row stays in place until its result is known, then the list is rebuilt and keeps its scroll position.
* **Browser grid on the Steam tab of the library window (WebView2, stage 1).** The tiles of the Steam tab, and the launcher tabs too, are now drawn by the built-in Edge WebView2 browser, so animated covers (GIF / APNG / WebP) are played by the browser and no frames are kept in PowerShell memory. Covers, greyed *hidden* games, check boxes, the right-click menu, the hover preview, the DLSS strip, source / VR badges and the opening of the card by click work as before. If the browser cannot start, hangs or crashes, the window returns to the old grid by itself; a single start failure is retried once, and the reason of every fallback is written to `libweb_fallback.log` in the program data folder. The switch is `$script:LibWebGrid = $false`. While the browser starts, the window stays invisible (up to 6 s) and appears at once with the first portion of tiles.
* **Grouping by collections in the library window.** The collections menu has the item *Group by collections*: the same games with a header for every collection. The headers have a *+* / *-* button on the right (like in Steam) that collapses or expands the group, and the row *Collapse all* / *Expand all* stands above the first group. The chosen view (*All collections* as a flat list or *Group by collections*) is remembered in `config.ini`; choosing one collection does not change the saved view.
* **Collections for new launcher games.** The launcher tabs (Epic, GOG, Ubisoft, EA, Battle.net, Xbox) get the *Collections* button with the same list as in Steam. It does not open a collection, it only chooses where the games added from any launcher tab (auto-import and the card) go. Several collections can be checked at once; *No category* clears the choice, collections that no longer exist in Steam are dropped from it. The choice is pinned to the games checked at that moment: games checked later get the new choice and the earlier ones keep theirs (the dimmed check marks), and the games already added are not changed. After games are removed from the library the choice is reset. The tooltip names the chosen collections, and the line with the parameters of the game card shows where the game will go.
* **The *Frames* button on the launcher tabs.** It replaces the plain list and has the same menu as on the Steam tab (*No frame*, *Launcher badge*, the frame sets) and the accent colour while a frame or a badge is chosen. The choice is remembered for the launcher and applies to new games; the question *apply to the games already added* is asked after the menu is closed, and it no longer waits for the list of Steam games to be read from disk again.
* **Window title bar in the colour of the window.** The caption of every window (main, library, settings, cards, messages) is filled with the background colour of that window, the title text is white and the frame has the same colour, as in the Steam window. On Windows 11 the colours are set through DWM; on Windows 10 the system does not accept a caption colour, so only the dark mode of the caption (white *minimize / maximize / close* buttons) is switched on.
* **The first click on an open context menu only closes it.** For the menu of a library tile and the menu of a game in the main window the click outside the menu (and its release) no longer reaches the element under the cursor.
* **Collapse all / Expand all** texts in Russian and English.

### Improved
* **Collections in the main window work with a mixed selection.** When new and added games are checked together, all of them are counted in the list: a click changes the choice for the new games (the *+* button applies it) and the pending changes of the added games (*Change collections* applies them). A collection that only some of the games have is shown by a dimmed check mark with the counter *n/total*; a full check mark is always a normal one.
* **Click on a partial collection.** A click on a dimmed (partial) item sets the collection for the remaining games, the second click removes it from all games, the third returns the previous state. *No category* is an ordinary collection now: a click on it (also on a dimmed one) marks it for all games and clears the other collections, and when all collections are removed it is marked by itself.
* **The *Import* block of the library window** is built like the *+* block of the main window: one common border for the button and the toggle that turns blue on hover and flashes after a click, the white *+* icon without text, the toggle on the right of the button and the counter of checked games over its corner. The label *Auto-import* is removed (the tooltip remains).
* **The buttons of the top bar of the library window do not flicker when the tab is changed.** The redraw of the window is switched off only while the panel mode changes (Steam tab <-> launcher) and the top strip is redrawn once.
* **The launcher button of the collections** shows the 2x2 grid icon and is highlighted while something is chosen.

### Fixed
* **The scroll bar flashed white when it appeared.** When a list grew from a few rows to a long one, the native (white) scroll bar of Windows was visible for one or two frames, because the dark overlay of the program was drawn later (its first paint waited until the thread finished rebuilding the list). The overlay is now painted at once when it is shown or moved, and the panels of the main window synchronise it right after the redraw is switched back on.
* **A piece of the old Steam icon stayed in the header of a panel** when the columns became narrower (a scroll bar appeared) while the redraw of the captions was switched off. The header panel now repaints its background.
* **Games checked together with pending collection changes lost their check marks.** The pending collection changes limit the check marks only while there are no new games among the checked ones; with a mixed selection the new games stay checked.
* **Dimmed check marks of the collection menus were drawn as normal ones** (the renderer reads the *dimmed* mode only when the accessible description of the item is an empty string, not *null*).
* **The collections of a game from a launcher were taken from the main window.** Auto-import of a launcher game without the card now uses the collections chosen on the launcher tabs of the library window.
* **Games imported from the library window were shown as *without category* until the restart.** The collections are read once when the window is opened, and the games added after that were written later; the cache is reset now.

### Changed
* Application version is now 2.3.9.

---

## [2.3.8] - 2026-11-29

### Added
* **Frames on animated WebP covers in the bulk change.** The buttons of the main window, the library window and the context menu now build the frame on an animated cover in the same background process as the card, one game after another. *No frame* on an animation returns the original animation. A game whose build failed goes to the error report; before, a cover without the frame was written silently and counted as success. The launcher badge on an animation, GIF / APNG and WebM are still skipped, but they are now listed in the final window instead of being skipped silently.
* **Common progress of the bulk frame change.** The main window uses the same bar above the bottom panel as the move and the bulk add (with the line *Frames: 3 of 12 - game name*), the library window uses its own bar at the bottom with a percent. The bar moves smoothly: the progress of the current animation is added to the number of finished games, and at the end it reaches 100 % and hides itself.
* **New cover grid of the SteamGridDB window on WebView2 (stage 1).** The tiles of the picker window (slots 1-4, not icons and not frames) are now drawn by the built-in Edge WebView2 browser, so WebM thumbnails play like on the site, without being split into frames. Selection, the *eye* preview (and the right mouse button), loading of the next pages while scrolling, *Choose your own* and own pictures with a cross work as before; the sort / filter panel is not in the new grid yet. If WebView2 cannot start, the old window opens as a fallback. The switch is `$script:SgdbWebGrid = $false`; the helper files are kept in the `webview2` folder of the program data.
* **Horizontal covers from all platforms in the *All templates of the set* mode.** The set has no horizontal covers of its own, so the frame set window now collects them from all platforms and stores of the list. The records are split into portions of 20 and one page is one request for each portion at the same time; the covers of the portions alternate, so the most popular ones of different platforms come first. The pages are loaded to the end while scrolling, as for a single game.
* **Floating *loading* indicator in the cover picker.** While the next page loads, a small bar with a rotating arc hangs at the bottom edge of the list at any scroll position, so it is clear that this is loading and not the end of the list. The place under the last row is reserved, so the bar does not cover the tiles.
* **Preload of the full animated cover.** While the cursor is over a SteamGridDB tile (or the tile is clicked), `curl.exe` already downloads the full file in the background (one file at a time). After the choice the slot takes the ready file instead of a long spinner.
* **The big preview of an animated tile opens at once.** The current frame of the tile is shown in the window immediately, with a rotating icon in the corner while the original is downloaded and decoded. For an animated WebP the first frame comes together with the decoding of the animation, so there is no separate pass.
* **Search field with a magnifier in both panels of the main window.** The field stands without its own border inside a frame panel 490 x 24 (centred vertically, as the search field of the library); the magnifier on the left is in line with the *select all* check box of the list header.
* **Text *Backdrop* for the sample-underlay check box of the frame picker** (ru / en / zh / es / pt / de).

### Improved
* **Search of upscaler libraries in the library window is much faster.** It runs in several threads (from 2 to 6, by the number of processors) that take the game folders one by one, so the stripes appear over the whole list at once. In every folder one `GetFiles('*.dll')` replaces about ten `File.Exists` checks (the second pass for `.sc_orig` backups does the same with `*.sc_orig`), and subfolders are listed without a separate attribute request. The *Only with libraries* filter turns on when all threads have finished the first pass.
* **The same speed-up for the upscaler stripes in the panels of the main window.** The background scanner made about 24 `File.Exists` checks in every folder and, for games without DLSS, went through the whole tree down to depth 12. It now does the same two `GetFiles` per folder, lists subfolders through `DirectoryInfo` and uses 2-6 threads. The results are the same as before.
* **Results of the upscaler search are kept on disk** (`libs_cache.json` in the program data folder). The panels and the tiles of the library window show the versions and the presence of libraries from the previous run at once, and the background search checks every folder again and replaces the values that have changed (the tiles are redrawn at that moment, without waiting for the end of the search). The file is written when the first pass is finished and when the search of backups is finished; an interrupted search is not saved. Records older than 90 days are dropped, a broken file is ignored, and deleting it resets the cache.
* **The *Saves* indicators of the panels appear faster.** For each row the program searched for the game shortcut: it listed the `shortcuts.vdf` files again and built an object for every shortcut (hundreds of games x hundreds of shortcuts). In the bulk mode the file list now lives for 3 seconds and the ready records of the shortcuts are kept under the key *file + modification time + size*, so outdated data are not used. The matching rules are not changed, and the single search (adding a game) works as before. The same saving applies to other bulk operations over many checked games (for example the list of collections).
* **The flags *saves found / has backup* of the panel rows are kept on disk** in the same `libs_cache.json`. After the *Saves* mode is chosen the icons appear from the file at once, and the background count checks them again and writes the file when it is finished.
* **The heuristic search of saves builds its folder index faster.** The folders of the two levels under the user roots are listed through `DirectoryInfo` (the reparse-point attribute comes with the listing, without a request for every folder), the key of a repeated folder name is calculated once, and the noise words are checked through a `HashSet` instead of `-notcontains` on an array.
* **Animated covers are smoother and the window does not freeze.** Tiles are played in full, without thinning and cutting of the frames. The frames of a card slot are prepared for the real size of the slot on the screen, taking the Windows scale into account (before it was 1.5 times more and only 90 frames per loop, so a long animation kept every 4th frame and played with a low frequency); a slot now keeps up to 300 frames (budget 120 MB), and long animations are resized with the faster bilinear mode. For WebM tiles the length (up to 30 s) and the frequency (up to 30 fps) are read from the file header without starting ffmpeg, and at most 120 frames per tile are kept (the extra ones are skipped evenly, the length of the loop stays). All tile jobs together take no more than about 14 ms of the interface thread per timer tick, the slots are served in turn, the visibility of a tile is checked at most every 250 ms, and the ffmpeg / `anim_dump` processes run with the below-normal priority.
* **The build of a frame on an animated cover is shown by the same spinner as the cover loading.** The transparent spinner stands in the centre of the cover, over the picture, without a plate (size 56 as in the game card); the corner badge is removed. It rotates by its own 50 ms timer while the build runs and is removed when it is finished or failed.
* **A single rotating icon in the cover pickers.** The spinner is drawn over the cover (transparent, without a plate, the mouse clicks go through to the tile) with a soft shadow; its angle is taken from the real time (one turn per second), so the speed is the same whatever timer calls the step. It keeps rotating until the animation is decoded and starts playing, also for GIF / APNG and for a WebM tile that waits for ffmpeg. The load timers of the picker, the frame set window and the editor tick every 16 ms instead of 70.
* **Slot 5 (icons) is shown in square 120 x 120 tiles** without empty margins at the sides, so more variants fit in a row. The size of the cover in the card itself is not changed.
* **The folder icon of the *Browse* buttons is redrawn** by the shape of the *file-and-folder* icon (a body with a bevelled tab and a back tab) and is a little taller.
* **ffmpeg is not downloaded at start any more.** It (about 100 MB, once) is downloaded in the background on the first animated SteamGridDB tile, if `ffmpeg.exe` is not yet in the program folder (the switch is `$script:FfmpegAutoDownload = $false`). Until then the tiles of the old window go through the full animated WebP. Three seconds after the start (when the window is already shown, and not while the list is scrolled) only *libwebp* (about 2 MB) is downloaded, if it is missing; the switch is `$script:StartupToolsDownload = $false`.

### Fixed
* **The *Collections* button of the library header was covered by the *Select all* check box.** The shift of the right-hand buttons was counted from the old base 336 (when the search field was narrower), and the *Filter* button now stands at 374, so *Select all* lay exactly on the collections button (x = 412). The base is now 374: *Filter*, *Collections*, *Select all*, *Clear selection* and the counter go in this order from left to right.
* **The drop-down menu of the library buttons stayed open during the whole operation.** The long work ran inside the click of the *Apply* item, and the menu closed only after the handler returned. Now *Apply* closes the menu first, lets the window redraw and only then starts the operation (frames, emulators and wrappers).
* **The card showed the cover without the frame, then a spinner and a new build of the animation.** The card takes the original cover and puts the frame on it again, and the cache of the frame previews is cleared at every start, so each first opening of a card with an animated frame waited for the build (15-20 s). If the card holds the ready cover from `grid` (the size matches the record) and the same frame with the same fit is chosen, this ready cover is shown at once, without a rebuild; the build starts only after the frame or the fit is changed.
* **The list of a panel flashed a black background and a white scroll bar.** On each transition *nothing found* <-> *there are results* the list was hidden and shown again, and for a moment an undrawn background appeared. The list is now always visible: when it is empty, it is simply covered by the caption.
* **Not all threads of the upscaler search were stopped.** When the search was restarted or the window was closed, only one of the PowerShell objects was released; now all of them are.

### Changed
* Application version is now 2.3.8 (2.3.7 was not released; its changes are included here).

---

## [2.3.6] - 2026-11-28

### Added
* **Emulator and wrapper editors in the library window.** When no game is checked, the *Emulator* and *Wrapper* buttons of the top bar are active and open the same list with *Add / Edit / Delete* as the settings, in a window like the frame manager (the same way as the *Covers frames* button opens its manager). With checked games the buttons work as before: they open the menu to change the emulator / wrapper. The tooltip without a selection shows the name of the section. After the window is closed, the buttons and the emulator indicator are refreshed.
* **Quick jump by the first letter in long menus.** In a drop-down menu with a scrollable list (for example, the RetroArch cores or the collections) a pressed letter selects the next item that starts with it (it goes round), the visible window is moved to the item, and *Enter* picks it. Menus with a built-in input field (search, new name) are not affected: the letters belong to the field.
* **Blue frame on hover for all buttons of the middle column.** *Saves*, *Libraries*, *Frames*, *Collections*, *Move*, *Refresh*, *ROMs*, *Wrappers* and *Remove from library* get the accent frame when the mouse is over an active button (the same as the *Add games* block). It is drawn over the button and does not touch its own border colour, which the modes and the busy state still control.
* **Highlight of the *Add games* block.** The frame of the whole block (the *+* button and the auto-import toggle) turns blue on hover and flashes for half a second after a click on the button or on the toggle.

### Improved
* **The *Add games* block is as wide as the other buttons of the column (42 px).** The *+* button inside it is 38 × 38 and its icon is 22 px (it was 20 px; a square with a cut-out plus looked smaller than the filled icons of the neighbours) and is drawn exactly on the pixel grid, without blur. The height of the block and the gaps between the buttons are the same as before, and the counter pill on *+* stands in the same place as on the other buttons.
* **The menu of the RetroArch cores opens like the other menus of the column.** Its left edge is just to the right of the column of buttons, it opens upwards with the bottom edge at the bottom of the RetroArch icon, and it does not depend on the width of the indicator panel. If it does not fit on the screen on the right, it is moved to the left.
* **Thin scroll bar in menus is now on by default.** Every long menu gets the rounded thumb on the right (the arrows ▲ ▼ stay). The place for the bar is reserved only if the list is really longer than the window, so short menus have no extra gap on the right. The highlight of an item does not go under the thumb, and the length of the thumb is recalculated after the menu is shown and on every change of its size (at the first opening it used to be longer than needed and became shorter only after the first scroll).
* **The caption of the emulator indicator** is now Segoe UI 8 in the main text colour, as the names on the tiles of the emulator picker (it was a grey semibold 9.5).
* **Columns of the emulator and wrapper tables in the settings** are fractions of the panel width (wrappers: name 30 %, file 27 %; emulators: name 17 %, file 30 %, extensions 20 %; the rest is for the arguments), so the tables fill the panel at any window width.
* **The progress bar of the main window is 16 px longer**, the percent label is narrower, and the *Cancel* button stays at the end of the bar.
* **The *Remove from library* button no longer disappears** when an action with upscalers, saves or collections is chosen: it is hidden only in the *ROMs* / *Wrappers* modes, where the indicator stands in its place. During a long action it keeps the same rule, so it never overlaps the indicator.

### Fixed
* **The icon of the *Wrapper* button of the library window flashed as the *Upscalers* icon.** After a click on the *Upscalers* button, the *Emulator* or *Wrapper* button opened its window (the editor or a menu), and when the window was closed, the icon of the wrapper button changed for a fraction of a second to the icon of upscalers. The cause was in the layout of the top bar: on every recalculation the *Upscalers* button was first put at the place of the *Wrapper* button and only then moved to its own place, and in between it could be drawn. Now every button gets its position once, directly to the final place, and only if it really changed. The *Saves* button does not jump to the right and back any more while the *Upscalers* row is unfolded.
* **A hole in the frame of a neighbour block after a counter pill was hidden or moved.** The pill sticks out over the frames of the neighbours (for example, over the block with the *+* button and the toggle) and covered a piece of their border. When it was hidden or moved, the form did not always redraw the neighbours under it, and a notch was left in the corner of the frame, especially while the window was busy with batch adding. The place is now repainted at once and once more after the current message is handled.
* **The data of the menu scroll bar was kept in the `Tag` of the menu.** Other handlers store their own data there (for example, the button that owns the frame menu), so the scroll bar and these handlers could overwrite each other. The bar now uses its own field.

### Changed
* Application version is now 2.3.6.

---

## [2.3.5] - 2026-11-27

### Added
* **Special collection *Library VR*.** A new item *Library VR* is in all collection menus (game card, library window, main window, context menus), next to *Favorites* and *Hidden*. It is not a Steam collection: for non-Steam shortcuts it is the `OpenVR` field of `shortcuts.vdf` (tick = `OpenVR` 1, untick = 0, the same as the *Add to Virtual Reality library* mark of Steam). Re-saving the path or the emulator of a game does not reset the field, and a new shortcut gets the mark when it is added with it. For installed Steam games the VR status is read from `appcache\appinfo.vdf` (`openvrsupport`) and is read-only: the check is grey and cannot be removed. The result is cached for 10 minutes and dropped when `appinfo.vdf` changes. As for other collection changes, Steam must be closed to write it.
* **VR headset icon on the tiles.** Games from *Library VR* get a 22 px VR headset icon in the top right corner of the tile of the library window, to the left of the *Non-Steam* / *ROM* badge (or of the Steam / launcher icon). The same icon stands in the source row under the horizontal preview that appears on hover.
* **Games hidden in Steam are shown dimmed.** A game from the *Hidden* collection is drawn in the library window with a grey, darkened cover and a dashed outline, in the general list and in every collection. The DLSS strip and the check box stay bright and the tile works as usual. After the card of a game changes its collections (for example, takes it out of *Hidden*), the collections are re-read before the tile is rebuilt, so the tile does not keep the old look.
* **Renaming of collections.** Every user collection in the collection menus (card, library window, main window, context menu) has a pencil button to the left of the red cross. It opens the *New collection name* window with the current name. Like creating and deleting, renaming is queued and applied with the other changes; until then the collection is shown under the new name in the accent colour. For non-Steam shortcuts the tag with the old collection name is renamed too, otherwise Steam would bring the old collection back from the tag. The status line reports *Collection “A” renamed to “B”* or *Collections updated: N created, N deleted, N renamed*. Deleting a collection cancels its queued renaming. The system collections (*Favorites*, *Library VR*, *Hidden*) have neither a pencil nor a cross. The new texts are in Russian and English; other languages show the English text.
* **Button *Apply changes (N)*.** For games that are already in Steam, when two or more of the three actions are chosen at once (change of the emulator / wrapper, frame of the covers, collections), the bottom button *Change collections* becomes *Apply changes (N)*. It runs them in a fixed order: first the emulator / wrapper (the shortcut changes), then the frames (the covers are redrawn for the new shortcut), then the collections. The tooltip lists what will be done (*Emulator: …*, *Wrapper: …*, *Frames: …*, *Collections: …*). The change of the emulator is part of the action only when it really changes something for the checked games (for a ROM that already has the same emulator, other than RetroArch, there is nothing to change). The checks are kept while the action runs. The choice of a frame is now stored together with the emulator and the collections.
* **Separate button *Add new games to the library*.** It is between the panels, above *Move game*, with the white Steam plus icon. A counter shows how many of the checked games are not in Steam yet. The button works independently of the bottom one: with a mixed selection (new and already added games) only the new games are added. The bottom button now always shows *Library / Import* (or *Restart Steam*).
* **Mini toggle of the auto-import** under the *Add games* button, in a common frame with it. It replaces the toggle with a caption in the bottom panel.
* **One *Cancel* button at the end of the progress bar** of the main window. It cancels the running action: batch adding, update / restore of the libraries, search / backup / restore of saves, calculation of sizes. The bar appears at once (it starts at 1%) and the button stays in place while the bar is visible; if the action cannot be cancelled (for example, deleting game folders), the button is inactive. The big bottom buttons no longer turn into *Cancel*. The bar is 110 px shorter, the percent stands at its end. In the library window the *Cancel* button now also stays in place and is active only while a cancellable action runs.
* **Counters of the checked games on the buttons.** A small pill sticks out of the top right corner of the button (it does not catch the mouse). Main window: *Saves* and *Libraries* (only when an action is chosen), *Frames*, *Collections*, *Add*, *Move*, *Remove from library* (red when Shift is held) and the *ROMs* / *Wrappers* modes (only games that can be processed in the mode). Library window: *Emulator*, *Wrapper*, *Frames*, *Collections*, the buttons inside the *Saves* and *Upscalers* rows and *Delete*. Without a selection the *Frames* button opens the frame manager and the *Collections* button of the library stays a filter; with checked games they work on those games.
* **RetroArch core by right click on the emulator indicator.** The drop-down list of cores under the panels is removed. A left click on the indicator picks the emulator, a right click on the RetroArch icon opens the menu of cores (the choice is kept in the profile). The menu is prepared in advance, so it opens at once, its height is limited and it is scrollable. The indicator is wider (140 px): under the *RetroArch* icon the full name of the core is shown on a second line. The tooltip explains both clicks.
* **Settings button in the *Library / Import* window.** A gear stands to the right of the *Back* arrow, with the same icon and colours as the gear of the main window (white, blue on hover). It opens the same settings. They open as a normal window over the library (centred on it, no taskbar button of their own), appear only after they are fully drawn (no white strips), and the main window behind the library stays hidden when they are closed. The *Refresh* button, the search field, the filter buttons and the counters moved 38 px to the right.
* **Icons of the emulators in the emulator list of the game card.** In the drop-down list (and in the closed field) of the *Emulator* row, every emulator now has its 16 px icon in front of the name, the same as in the settings and in the indicator. The names stay aligned even if an emulator has no icon.
* **Thin scroll bar in long drop-down menus** (as in the other lists of the program): a rounded thumb on the right without arrows. It can be dragged with the mouse and a click on the bar scrolls by a page. It is used, for example, in the menu of the RetroArch cores.
* **Tooltips of inactive buttons in all windows.** A disabled control does not get the mouse, so its tooltip never appeared. One common timer now shows it by hand. Tooltips are not shown while any menu of the program is open, and the one that was shown is removed at once, so the tooltip of the button that opened a menu no longer lies over it.
* **Trash item in the context menus.** *Remove from library* is the last item of the menu of a non-Steam game (panels of the main window and tile of the library, after a separator). The trash icon is white, red while Shift is held (the colour changes live while the menu is open): the game folder is deleted from the disk as well. The rules are the same as for the button between the panels. The *Add to library* item has a new outline icon (a square with a plus), and tooltips do not overlap an open menu.

### Improved
* **Main window: new layout of the button column.** Ten places with a step of 50 px between the panels: *Saves* 48, *Libraries* 93, *Frames* 143, *Collections* 193, *Add* 243, *Move* 293, *Refresh* 343, *ROMs* 393, *Wrappers* 443 and *Remove from library* / the emulator indicator 493. The top of the column is level with the top of the path fields (they are 5 px lower, and the lists are 5 px shorter), the bottom of the last button is level with the bottom of the lists. The unfolded block over *Saves* now fits into the window.
* **Active modes are green.** The icons of the active mode buttons (*ROMs*, *Wrappers*, *Libraries*, *Saves*, *Frames*, *Move*) and the star of a favourite are now in the green of the Steam Commander logo, with the blue frame when an action is chosen; on hover they are blue. The knob of a muted toggle is grey. While the frame manager is open, the *Frames* button looks active. While *ROMs* or *Wrappers* mode is on, only its actions are available and the other action buttons are inactive; the mode no longer drops the chosen frame and collections for new games.
* **New and redrawn icons.** *Backup* uses the *Downloads* icon of Steam, *Search for saves* a magnifier with a glare, *Saves* a floppy disk, *Update upscalers* a gear with an arrow up, *Restore* two arrows around a clock, *Refresh* two circular arrows; the *Back* arrow of the library is now a vector contour (grey, white on hover). The icons of the active buttons have one size, and the *Settings* button flashes green before the window opens, as *Refresh* and *Add* do.
* **Button *Library / Import* of the main window** shows the Steam icon, the text and, after it, the icons of all launchers that have a tab in the library. The caption in the text is shortened to *Library / Import* in all six languages (it was *Library / Import / Saves / DLSS Swap*).
* **Collection lists.** System collections of Steam are always at the top, in the order *Favorites*, *Library VR*, *Hidden*, and a line separates them from the user collections (these are sorted by name). In the library, the bar on the left of a system collection is bright. The filter list of the library now shows all collections as Steam does (also *Hidden* and the empty ones), and *Uncategorized* means games that are in no collection other than *Hidden*.
* **Upscaler libraries.** The tiles in the settings, the card and the library follow a 3 × 3 order: NVIDIA (DLSS, DLSS FG, DLSS RR), AMD and XeLL (FSR DX12, FSR Vulkan, XeLL), Intel (XeSS, XeSS FG, XeSS DX11); *FSR VK* is now *FSR Vulkan*. Tooltips with the full names are now translatable texts. The version is shown as in DLSS Swapper: for FSR the version of FSR from the manifest comes first and the version of the DLL stands in brackets, for example `v3.1.4 (v1.0.1.41314)`; the lists are sorted by the same version. The name of a tile now has priority over the status (the status takes the rest; before, 96 px were kept for it and *FSR Vulkan* / *XeSS DX11* did not fit).
* **Preview window of covers** gets its own icon in the title bar: the logo for SteamGridDB, a dark magnifier (as on the button of the card) for own and local files instead of a folder.

### Fixed
* **Closing Steam could end in a blue screen (`CRITICAL_PROCESS_DIED`).** The list of processes to close was built by `ParentProcessId`, but Windows does not check that the parent is alive and reuses PIDs, so `csrss.exe`, `wininit.exe` or `winlogon.exe` (their parent `smss.exe` has long ended) could be taken for children of `steam.exe` and killed. Now a process is taken as a child only if it was created after its parent, system and protected processes (`System`, `smss`, `csrss`, `wininit`, `winlogon`, `services`, `lsass`, `svchost`, `dwm`, `explorer` and others) are never put in the list, a child must be in the same session as `steam.exe`, PID 4 and lower is skipped, and the list is checked once more before `taskkill`. When in doubt, the fallback without a tree is used (`steam.exe` and `steamwebhelper.exe` only).
* **The tables flickered.** The tables of the program that used the standard list control were redrawn on the screen row by row when the mouse moved. They are now drawn through one common buffer (`WS_EX_COMPOSITED` and a bitmap in memory); if this type cannot be built, the usual table is used, as before.
* **The status and the language icons of the card were covered in the batch mode.** In the card of a batch (no *Saves* row) the empty hint of the launch options lay over the status text and the icons of the cover languages, leaving only lines of them. The hint is now shown only when it has a text and stands in the status row to the right of the status. The status does not cover the language icons either: its width is fitted to their panel on every change of the text.

### Changed
* Application version is now 2.3.5.

---

## [2.3.4] - 2026-11-22

### Added
* **Icons in the emulator and wrapper tables of the settings.** The *Name* column of both tables now starts with the icon of the program (16 px, the same icon as in the emulator / wrapper indicator and the pick lists), and the name moves to the right of it. If a program has no icon, the name stays at its place. The icon of a wrapper is refreshed when it is added or edited.
* **Red cross in the *Saves* row of the game card.** If the saves of the game are not found, a red circle with a white cross now stands at the place of the green check (with the tooltip *Saves of this game were not found*); before, the place stayed empty. Translated into all six languages.
* **Saves buttons are locked when no saves are found.** In the *Saves* row of the card, if the saves of the game are not found, only the search (magnifier) button stays active; the *Folder*, *Backup* and *Restore* buttons are inactive (greyed out) until saves are found. *Restore* also needs an existing backup, as before.

### Improved
* **Order of the *Upscaler libraries* bottom row in the settings is reversed.** The *Update on add* check box with its label is now at the start of the row, and the buttons *Select latest*, *Update all* and *Folder* are at the end of the row (aligned to the right edge of the block); before, the buttons were on the left and the check box after them.

### Fixed
* **The hourglass cursor could stay on the panel of the library window after applying frames.** When the tiles were rebuilt while the hourglass was already on, the window remembered the hourglass itself as its "previous" cursor and put it back as a permanent one. It is now remembered as the normal arrow. The hourglass is also shown at once after pressing *Apply*, not only after the mouse moves.
* **Hourglass cursor during long waits without a progress bar.** After applying frames to the selected games in the *Library / Import* window, the cursor now stays an hourglass until the tiles are rebuilt (before, it went back to the arrow right after the covers were written, while the window kept working). The same is done after changing the emulator or wrapper and after saving the card of a game in the library, after changing the emulator or wrapper in the main window, and after changing collections there.
* **Text in the settings tables flickered**, especially when the cursor moved over them. The tables of emulators and wrappers and the list of backups were drawn without double buffering, and the upscaler tiles painted their child controls one after another over a cleared background. The tables and the panels with them now use double buffering, and the panel of the upscaler libraries is drawn through one common buffer. The settings tabs are redrawn after the window is shown, so no light strips are left at their edges.
* **The *Restore* button of the saves row was active when there were no backups.** The check for a backup counted any `.zip` file in the game backup folder, while the list of backups accepts only archives named by date (`yyyy-MM-dd_HH-mm-ss`), so with a foreign archive in the folder the button was active but the list was empty. Both now use the same rule, and the button is inactive when there is no backup.
* **The card of an already added game no longer changes its frames by itself.** Before, when the card of a game that is already in Steam was opened, the frame set of the selected emulator profile (and the launcher badge) was put on the covers at once, so the card did not show what is really set in Steam. Now the card of an existing game shows its current state without any changes. The frame set of a profile is applied to such games only after your confirmation when the emulator profile is saved, or in the card when you change the emulator or the frame yourself. For a new game nothing changes: the frames of the profile are applied when the card is opened.
* **The green check in the *Saves* row of the game card was hidden.** The check mark between the *Saves* label and the folder button was placed under the label (the label covers x=20..110, the check stands at x=91), so it never showed even when saves were found. It is now brought to the front, like the check marks of the *Name* and *Launch* fields.
* **Launcher badge detection is made reliable.** The comparison of the chosen frame set with the launcher badge set in the emulator window, in the wrapper window and in the card now takes the id from one common function instead of reading the script variable directly, so the badge owner (`emu:` / `wrap:`) is assigned the same way everywhere.

### Changed
* Application version is now 2.3.4.

---

## [2.3.2] - 2026-11-20

### Improved
* **The long fields of the game card are 10 px shorter.** *Name*, *Launch* / *Emulator*, *ROM* and *Launch options* (with their drop-down lists) end at x=525. Everything to the right of them moved 10 px to the left with the same gaps: the *Steam | SGDB* switch, the folder and *Run* buttons, the *Core* / *File* fields, the multi-disc row and the *Wrapper* check box. The freed space goes to the *App ID* label.
* **The wrapper field is stretched to the common right edge.** Since the collections button moved to the top row, the wrapper drop-down reaches x=860 (it stopped at 828 before). The *Core* and *File* fields of ROM cards are wider by the same 10 px and also end at x=860.

### Fixed
* **The *SGDB ID* label was wrapped onto two lines** in the cards of ROMs. The width of the label is now measured by its text (*App ID* / *SGDB ID*) and it grows to the left, so the text always stays on one line.

### Changed
* Application version is now 2.3.2.

---

## [2.3.1] - 2026-11-20

### Added
* **Check of Steam logo service files.** Earlier versions wrote a stub `{"appid":..,"Count":1}` into `config\librarycache\<id>.json`. Steam does not create such a file and, because of it, the logo of a game could disappear. Once, the program now finds these stubs in the configured Steam profiles and offers to replace them with a file in the Steam format. The logo position is taken from `config\grid\<id>.json`, so it is not lost; a file that Steam has already rewritten is not touched. If Steam is running, it is closed and started again. The result (fixed / failed) is shown in a message; if Steam is not configured or closing Steam was cancelled, the check is repeated at the next launch. The flag `libCacheStubCheckDone` is stored in the settings. Translated into all six languages.
* **Red clear button in text fields.** The red circle with a white cross (as in the game card *Name* field) is now at the end of most text fields: the search fields of both panels, the library search (it replaces the old grey cross), the launch options and the name of the game card, the name, extensions and arguments in the emulator and wrapper windows, and the API key fields in the settings. The cross is grey and inactive while the field is empty, a click clears the field and returns the focus into it; the text no longer goes under the cross.
* **Core submenu of RetroArch.** In the context menus of the panels and of the library, the RetroArch item opens a submenu with its cores on hover (instead of the *Name…* item that opened a separate window). The current core is checked, the first item is *core from profile arguments*; choosing a core applies it at once. The list is read once per session and cached, and the cores of all RetroArch profiles are preheated in the background by a timer, which waits while the lists are scrolled.

### Improved
* **Game card layout.** The *Saves* block is now a separate row under *Launch options*, in the same format as *Name* and *Launch* (label on the left, green check at x=91, buttons from x=115); the status text of the launch options stands to the right of the buttons. The status line and the cover slots are placed under it, and the card grows by 32 px. Cards of ROMs and the bulk edit have no saves row and keep their size.
* **Collections button of the card** moved to the top row, to the right of *App ID* (next to the *Steam | SGDB* switch), at the same place in ordinary, ROM and licensed cards.
* **Collections list is aligned with the button.** After it opens, its right edge is set to the right edge of the button, so the list no longer sticks out beyond the card when its size changes (scroll arrows, minimum width).
* **The *App ID* field** is 66 px wide (the label is narrower by the same amount), so a long ID fits into the field and the label *SGDB ID* is not cut.
* **Faster list of RetroArch cores.** The display names are taken from the `*_libretro.info` files in one pass over the folders (only the first 4 KB of each file is read) instead of a separate search for every core.
* **The background refresh of the frame template list is gentler.** A step checks 10 thumbnails instead of 25, the interval between steps is 1.2 s instead of 0.4 s, and a step is postponed while a mouse button is pressed (dragging, selecting).

### Fixed
* **The logo of a game added to Steam disappeared.** When a shortcut was created, `config\librarycache\<id>.json` was written as the stub `{"appid":..,"Count":1}`, which Steam does not understand (it expects an array of pairs). Now a new file, or an old stub, is written as Steam does it (`[["achievements",{...}]]`); the logo position stays in `config\grid\<id>.json`.
* **A failed refresh of the frame templates was repeated at every launch.** If the list file was not rewritten (a collection did not answer, the new list was shorter), the time of the attempt is now stored in `Frames\cache\sgdb_template_refresh.txt`, and the next attempt is not made earlier than after `$script:FrameListRefreshDays` days.

### Changed
* Application version is now 2.3.1.

---

## [2.3.0] - 2026-11-19

### Added
* **Recommended frame templates in the emulator window.** The *Frames* list of the *Edit emulator* window now starts with starred (★) entries taken from the SteamGridDB platform list: the platform of the emulator (by profile name, core and extensions) and the entry of the emulator itself (*Dolphin (Emulator)*, RetroArch, ScummVM, EDuke32). A recommendation that has no frame set yet is grey with a green plus on the right; choosing it opens the frame set window with the name and the search already filled in, and after saving the new set is selected for this emulator and *Use frames* is switched on. Cancelling returns the previous item. Sets that already exist and match are starred too. Multi-platform emulators (RetroArch and similar) get only their own entry, not per-platform frames. The recommendations are recounted when the list is opened, in case the name, the extensions or the core were changed.
* **Built-in frame template list.** The list of templates is now embedded in the program (compressed), so a new user gets the platform list and the first click on the search field instantly, before any file in `Frames\cache` exists.
* **Background refresh of the template list.** Once per session, when the platform list is first opened, and only if the list file is missing or older than 3 days, the program checks SteamGridDB for new collections (*templates*, *template*, *frames*) in small steps by a timer (the first step 20 s after the click), checks their thumbnails for a transparent area and rewrites the list file. The window stays free between the steps; new platforms appear at the next launch. The file is not overwritten if some known collection did not answer or if the new list is noticeably shorter than the current one. A list of collections found useless by the scan is skipped by the search.
* **New platforms and emulators.** *Nintendo Switch 2*, *PlayStation 3* and *PlayStation 4* are added as platforms (they have no file extensions, so they do not appear in the *Extensions* drop-down), and the emulators **Eglantine** (Switch 2) and **Nestopia** (NES / Famicom) are added to the known presets. RPCS3 now belongs to PlayStation 3 and shadPS4 to PlayStation 4 (before they had no platform).
* **Clear button in the search field of the frame set window.** A red circle with a white cross at the end of the field clears it (as the red delete circles of the collections); while the field is empty the cross is grey and inactive.
* **Developer option `$script:FrameDeepScan`** (off by default): a one-time deep scan used to build the embedded template list (any number of grids in a collection, up to 200 collections, up to 20 pages per collection, more search words). Must stay `$false` in a release.

### Improved
* **Loading animation on the cover slots of the frame set window.** While a cover is being downloaded (after a choice in the picker, after a file is picked, or when the covers of a new set are filled in), the thumbnail shows the same spinner as the game card; it disappears when the download is done or fails.
* **The frame set name follows the chosen section.** The name is replaced every time a platform is picked (before it was filled only when the field was empty).
* **A frame set created from the emulator window is bound to that emulator.** Its *Use for* item is ticked and locked, so the set cannot be left without a binding.
* **The opening of the template list is faster.** An out-of-date list file is used at once (its age only starts the background refresh), and the search for new collections no longer delays the first click.
* **Platform detection of frames is more exact.** *Nintendo Switch 2* is recognized before *Nintendo Switch* (a *Switch 2* is no longer taken for a Switch), *Super Nintendo Entertainment System* is no longer taken for NES, *PlayStation 2 / 3 / 4 / 5* are matched by the *Sony PlayStation N* spelling too, and *Xbox* no longer matches *Xbox 360*, *One*, *Series*, *Cloud* or *Game Pass*.
* **The known emulators list is sorted alphabetically.**

### Fixed
* **The frame set made from a recommendation was not selected.** The result of saving could contain extra output of nested calls, so the new set was not found and *No frame* stayed selected; the set is now found reliably.
* **A set without a vertical frame is hidden in the emulator's frame list,** except the one that was just created or is selected now.
* **Choosing *No frame* is detected by the item id, not by the position,** so the *Remove frames* flag and the saved frame set of an emulator no longer depend on the order of the list; a recommendation that was not created is never saved as a frame set.
* **Platforms without extensions no longer wipe the *Extensions* field** when picked in the platform drop-down.

### Changed
* The old frame list lifetime (7 days) is replaced by a 3-day refresh interval; an old file is no longer discarded.

---

## [2.2.9] - 2026-11-18

### Added
* **Only one copy of the program can run.** A second launch no longer starts: it brings the window of the running copy to the front (restoring it if it is minimized), or shows an *already running* message if that window cannot be found yet. The check is the very first thing the script does, before the splash screen, so the second launch closes at once. A crashed copy releases the lock by itself.
* **The splash screen shows the program cover.** The status text and the progress bar sit under the *COMMANDER* caption; if the picture cannot be decoded, the old plain splash screen is used.
* **MIT license badge.** A green badge to the right of the GitHub link in the About window; the tooltip states the license in a few words. Translated into all six languages.
* **Right click on a preview opens it full size.** The Background and Logo preview and the Icon slot of the game card now do the same as their magnifier; the icon is picked with the left button only.
* **More frame templates.** The list of SteamGridDB collections used for frames grew from one to fifteen (templates by different authors, box, disc and banner collections), and collections can also be found by searching the site. Templates from the added collections are kept only if their thumbnail has a transparent area in the centre, so service pictures and ready-made game covers do not get into the list. The result of the check and the final template list are saved in `Frames\cache` (`sgdb_template_probe.txt`, `sgdb_template_list.json`), so the next launches do not check the thumbnails again.

### Improved
* **No more empty cover picker with loading animations.** When a game has covers on SteamGridDB but none of them has a transparent area, the picker used to open, spin its placeholders and only then say that nothing was found. The transparency is now checked before the window opens (the first pages of the site are loaded if needed); if nothing suitable exists, the choice of your own file opens at once, the same as for a game without covers.
* **The panels of the main window no longer blink while the saves are searched.** The background count of the *Presence* / *Backup* flags used to redraw both lists as a whole every 100 ms, and the rows were seen repainting from top to bottom for the whole count. Now only the visible rows whose value has just been counted are redrawn.
* **The frame cache does not pile up.** Ready previews with a frame, launcher badge previews and the temporary files of the bulk change used to stay in `Frames\cache` forever (hundreds of megabytes, including covers of games that are not in the library). The folder is now emptied at startup and when the program is closed; the previews are built again when needed. Finished covers in `config\grid` and the originals in `Frames\orig` are not touched, and neither are the two service files of the template list.
* **Faster upscaler library search in the main window.** The folders of the panels are checked by 2-4 threads taking tasks from a common queue instead of one thread.
* **The *Only with libraries* filter of the Library works while the search is running.** The list is updated as the results arrive (not more often than once in 2.5 s) and is recounted right after the first pass, without waiting for the long search of `.sc_orig` files.
* **Single-choice menus are cleaner.** With one game, the lists of emulators, wrappers and frame sets show just a check mark at the current item, without empty squares; the squares stay for several games, where they show how many games have the item. *Change for all games* items show no check column at all.
* **The favorite paths list.** The empty icon column is removed so a path starts at the left edge, exactly under the text of the path field; a second click on the arrow button closes the list.
* **Library toolbar.** The *Import* button is shorter (*Import* instead of *Import to Steam*) and narrower, which leaves more room for the path field. The counter takes only the width it needs, the list of launcher frames can be wider and its drop-down is as wide as the field.
* **The frame position window for vertical covers.** In a narrow window the slider was squeezed to a dot: the buttons now go to a separate row and the slider uses the full width. The hint is shorter and wraps to a second line when needed.
* **Menu icons.** The red delete circle and the green *Create collection* circle are drawn on the pixel grid (12 px, no blurred edge), and *Create collection* stands in the same column as the delete circles.
* **The frame set window shows the wait cursor** during the whole loading of the template list.

### Changed
* The check of template thumbnails is limited to 20 seconds (it was 30).
* The detailed `Frames:` diagnostic lines are written to the log only when `$script:FrameLogEnabled` is switched on (off by default).
* Application version is now 2.2.9.

---

## [2.2.8] - 2026-11-17

### Added
* **Cover frames.** A frame (a template with a transparent window, taken from SteamGridDB or from your own file) is laid over the vertical cover when a game is saved. Originals are kept, so a frame can be changed or removed at any time.
  * **Frame sets.** A set is a pair of frames, vertical and horizontal, or just one of them. It is created in a small window (search on SteamGridDB, a name, two thumbnails; a click on a thumbnail opens the cover picker). Templates are found by platform, with a *Only templates with a transparent area* check box. The *Frames* manager lists, edits and removes sets; templates no set uses any more are cleaned up.
  * **Frame button in the game card** (in the vertical and horizontal cover slots): no frame, the launcher badge or a set, *Fit cover*, *Link panels* and the *Change position...* window (wheel = scale, drag = shift, *Enter* saves, *Esc* cancels, double click = centre).
  * **Binding to emulators, wrappers and launchers.** The *Use frames* check box and a set are chosen in the settings of an emulator or a wrapper, and in the launcher tab of the Library. For a launcher the *Launcher badge* variant draws the launcher icon on the cover (top right on vertical covers, top left on horizontal ones). Games already in the library are changed only after a confirmation.
  * **Frames for many games at once.** In the Library there is a *Frames* button and a context menu item for the ticked games (the same check list as the wrappers have), in the main window a frames button: with nothing ticked it sets the frame for new games, with games ticked the bottom button becomes *Change frames (N)*.
* **Collections can be created and deleted in the main window.** With no game ticked the collections button opens an editor: names, a cross to delete and *Create collection...*. Changes are applied once with the *Change collections* button (Steam is closed one time for the write; in the manual restart mode they are queued).
* **Upscaler libraries for the whole list.** With no games ticked the *Update libraries* and *Restore originals* buttons offer to do it for every game of the current list (with a confirmation that shows the number of games).
* **Magnifier button for covers.** The *eye* of the cover picker and of the vertical / horizontal slots of the game card is replaced by a magnifier with a plus. The Background, Logo and Icon slots of the card get their own magnifier for a full-size preview. The Background and Logo magnifiers stand to the left of the *Change background* / *Change logo* buttons.
* **Icon slot: the EXE button is in the slot header.** The row is now, from right to left: source badge, *EXE*, magnifier. Nothing moves when a badge appears or disappears. While the icon is taken from the EXE, a gray Steam or SteamGridDB badge (the source chosen at the top of the card) is shown in place of the empty space.
* **The wrapper list has *Remove wrapper*** with the red icon, under a separator at the end of the list, the same as in the Library window (it was a separate item of the main menu).

### Improved
* **Interface polish.** Check lists of the context menus (wrappers, emulators, frames, collections) look and scroll the same in the main window and in the Library: squares and icons, the wheel with a window of 18 items and arrows, fixed *Apply* / *Remove* items. Buttons in the headers of the card slots got exact spacing and the groups of *Change logo* / *Change background* are separated so they do not blend together. Check marks and crosses of the Library are drawn sharper. Upscaler versions are shown with the same prefix everywhere (*DLSS v310.9.16*, *FSR v1.0.2.3802*, *XeSS v1.3.1*). A successful change or removal of a wrapper in the Library no longer shows a message window; warnings and errors are still shown.
* **Lists redraw faster.** The `shortcuts.vdf` parse is kept between calls, the saves and backup flags of the rows are warmed up in the background and drawn from the cache, and an empty result is cached too, so the lists no longer recount every row on each redraw.

### Changed
* The texts of the cover frames are translated into all six languages.
* Application version is now 2.2.8.

---

## [2.2.7] - 2026-11-13

### Added
* **Steam collections can be created and deleted from the program.** The collections menu now ends with a *+ Create collection* item (a name dialog), and every collection row has a *minus* button that deletes it (games stay in the library). The program does it the way Steam itself does: a record is added to (or replaced by a tombstone in) `cloud-storage-namespace-1.json` and the collection object is added to / removed from `localconfig.vdf`, for every profile. Non-Steam tag collections of the shortcuts are cleared on deletion, otherwise Steam would create the collection again. Steam must be closed for the write.
* **Manual Steam restart mode now queues collection changes.** If Steam is running, moving games to / from collections, collection changes in the game card, clearing the collections of removed games and creating / deleting a collection no longer open the *close Steam* window and no longer block the work: the changes are queued, shown in the interface at once and written when the *Restart Steam* button is pressed (or Steam is closed). One backup of the collection files is made per whole queue.
* **Full-resolution cover preview in the SteamGridDB picker.** An *eye* button in the centre of every cover tile (and a right click on the tile) opens the cover in its own window: the thumbnail is shown instantly while the original is downloaded in the background (`curl.exe`, with a fallback to `Invoke-WebRequest`). The window is fitted to the picture's proportions; animated APNG / WebP covers play, WebP shows its first frame, WebM cannot be shown and falls back to the thumbnail. A one-line info bar shows the author, likes, views and upload date of a SteamGridDB cover. *Esc* or a click closes the window. Your own covers and icons from disk open straight from the file. The tile's context menu is replaced by the preview (deleting a cover is still done with the red cross). The like / view / download badges of the tiles are drawn in code (heart, eye, arrow).
* **The *Launchers* filter.** The games filter has a *Launchers* check box and a box for every launcher (`launcher:<id>`), linked the same way as *Wrappers*: ticking a launcher ticks *Launchers*, ticking *Launchers* ticks all of them, unticking it unticks all, unticking the last one unticks *Launchers* as well. Translated into all six languages.
* **Xbox / Microsoft Store games are launched through `shell:AppsFolder\<PackageFamilyName>!<AppId>`.** The package family and the AppId are taken from the installed package (the name comes from `MicrosoftGame.Config`), so `SCLauncher` follows the processes of the package.
* **Shift + trash button also deletes files and folders that are not in the library.** With *Shift* held, ticked files and folders of the panels (not games of the library, not licensed Steam games) are deleted from the disk after a confirmation that lists them; they do not go to the Recycle Bin. Folders go through the same safety checks as game folders (not a drive root, a link, a system or user folder, not the Steam folder or a panel root, no exe of a game that stays in the library). Declining the confirmation cancels the whole action. Games of the library are removed from it first.
* **Progress of folder deletion.** Folders are deleted file by file, with a progress bar of the main window and the status *Deleting folder "..." : N%*; whatever remains is finished by the old method (`cmd rd`, retries). Links / junctions are removed as links, the target is not touched.
* **Right click on a tick selects a range** from the anchor to that row, the same as *Shift* + click, without opening the context menu.
* **Cascade closing of the window chain** (main window -> game card -> SteamGridDB -> cover preview). The windows are modal, and Windows disabled the owner, so the *close* button of the taskbar preview did nothing for any window except the topmost one. Owners are now enabled after a dialog is shown and the modality is kept by the program itself (clicks and keys in a window that has another window above it are swallowed). Closing a window first closes all windows above it, then itself: closing window 4 closes only it, 3 closes 3 and 4, 1 closes the whole program. If a window above refuses to close, the cascade stops.
* **The hand cursor is shown over all buttons,** check boxes, radio buttons and links of every program window (controls added later included), unless a cursor is set explicitly.
* **Saves remember where they were found.** `defined_saves.json` now stores the source of every path (Ludusavi, crack emulator, heuristics, Steam Cloud); the labels in the saves windows show the real source. Old records without the field keep the general label. The backup archive has a readable list of where the saves were on the disk (folder `f<N>/` <- original full path).
* **Startup, console-flash and window-flash diagnostics (developer tools).** Three flags at the top of the file (`$script:StartupDiag`, `$script:ConsoleFlashDiag`, `$script:WindowFlashDiag`; all `$false`, each also needs `$script:SgdbTimingLog = $true`) write `STARTUP`, `CONSOLE-FLASH` and `WIN-*` / `PROC-*` lines to the timing log: time before the first script line, every `Add-Type` (cache hit / compiled), the startup stages with line numbers, a summary with the main culprit, and a trace of every short-lived console / terminal window with its parent chain. When the flags are off nothing is compiled and no watcher threads are started.

### Improved
* **Restarting Steam works the same everywhere** (the button, the end of batch adding, moving games): Steam is closed at once and forcibly, as in *Close-SteamForWrite*, without `steam -shutdown`. With the soft close Steam waited for the programs started through it, including this one, and showed the *Shutting down Steam...* window.
* **Steam's own close request no longer closes the program.** When Steam is exiting (menu, update) it asks the windows of the programs it launched to close; the main window and the Library ignore that request. The program is closed only by the user (the cross, *Alt+F4*).
* **The *Remove from library* button is always visible** between the panels (except in the *ROMs* / *Wrappers* modes, where the emulator / wrapper indicator takes its place). When there is nothing to remove it is simply inactive; it reacts to *Shift* at once, and with *Shift* it also counts files and folders that are not in the library.
* **The Library's back arrow is drawn like the one in the Steam client:** a thin arrow without the round backing, gray, white on hover and darker when pressed.
* **The gap between the main button and its slide-out sub-buttons** (*Libraries*, *Saves*) is exact: 1 px dark, 1 px blue line of the backing, 1 px dark.
* **Several ticked games: the emulator and the RetroArch core are preselected** when they are the same for all of them, so the check mark in the menu and in the core window shows the common value.
* **Wrapper games get the wrapper icon in the corner** of the tile and of the row (the same way as the emulator icon of a ROM), with *Non-Steam* next to it; a wrapper has priority over a launcher, as in the filter.
* **Ticks and frames of the Library tiles are reset reliably after moving games to a collection.** The grid is rebuilt with a delay and used to bring back cached tiles with the old ticks; with an empty selection the tiles are now cleaned for about 12 seconds, tiles hidden by a filter are synchronised with the current selection when they come back, and the redraw is done even if the selection data was already empty.
* **The card window icon follows the game:** for an already added game it is the icon of the chosen EXE (the program icon if there is none); the cover picker window of your own files has the folder icon, like the *Local* badge.
* **Own covers have a folder icon under the frame** (icons taken from an EXE keep the *From EXE* caption), and the badge of a manually added cover has a tooltip.
* **The sound after saving or adding a game in the card is gone:** the system *Asterisk* sound no longer plays; the result is shown in the status line.
* **The launcher client is closed by the watchdog, not by `SCLauncher`.** Epic, GOG Galaxy, Ubisoft Connect, EA app and Battle.net started together with a game are closed by a separate process outside the Steam tree. Before, `SCLauncher.exe` stayed alive for 12-25 s while waiting for saves and closing the client, and Steam kept showing the game as running. The processes of every launcher are now tracked the same way (before: EA / Battle.net only), and the stop request from Steam is logged as `WM_CLOSE from Steam`.

### Fixed
* **Backups no longer contain old backups.** When Steam Commander itself is added to Steam, the saves heuristics found its own folders by name, so the archive included earlier backups, grew on every run and its hash never matched, so *no changes* never appeared. The program's data folder (`%AppData%\Steam Commander`, with the storage and the default backup folder), the type cache (`%LocalAppData%\SteamCommander`) and the backup folder (wherever it is set) are no longer treated as saves, and their files are skipped in a found folder.
* **Selection after a collection change:** ticks and frames of tiles hidden by a filter no longer stay on them when they return to the grid.

### Changed
* 27 new interface texts are translated into all six languages.
* Application version is now 2.2.7.

---

## [2.2.6] - 2026-11-09

### Added
* **Steam is closed without closing the program.** When Steam is restarted (after removing games, swapping an emulator / wrapper, writing shortcuts and so on), the program no longer kills its own process: if Steam started the program, it is a child of `steam.exe`, and the old `taskkill /T` took the program down together with the Steam tree. The list of processes is now built by hand (every `steam.exe` and its descendants except the program itself); if that fails, a fallback closes only `steam.exe` and `steamwebhelper.exe`.

### Improved
* **The file panels no longer flicker.** Switching the mode, refreshing the panels and receiving scan results used to blank both lists for a moment and then redraw the rows one by one from top to bottom. The panels now erase their background only below the last row, and a refresh runs with list redrawing suspended: the old rows stay on screen until the new list is ready and then appear in one update. Resetting the ticks, the selection and the columns is applied in one piece as well, and the old selection is cleared so the list is not scrolled to the previously selected game.
* **Scrolling and redrawing the panels is faster.** The emulator column looked up the profile of each row through all shortcuts of the library on every repaint. The result is now cached per row and reset whenever the list of installed games changes.
* **The slide-out menus (*Libraries*, *Saves*) are folded before the panels are refreshed,** so no dark squares are left in their place.
* **The *Library / Import* window has no taskbar button while it is minimized.** A minimized library used to leave a second preview next to the main window; it is now hidden from the taskbar and gets its normal style back when the window is restored.
* **The main window stays clickable during long operations** (batch adding, saves, covers): its *disabled* state no longer sticks, so a click on the taskbar preview restores the program.
* **A successful emulator or wrapper swap no longer opens a window.** The result is written to the status line; a window is shown only for warnings and errors. After the swap the panels are re-read (ticks are kept), so the emulator column and the icons are up to date at once.
* **The *Remove from library* button is shown for a mixed selection.** If both new and already added games are ticked, both the *Remove from library* button and the bottom *Add new games to the library* button are available. The tooltip counts only the games that can really be removed. Games that are not in the library are never removed, with or without *Shift*.
* **The trash button shows how many games it will remove.** A small counter badge appears in its top-right corner (blue, red while *Shift* is held; `99+` for large selections). It counts only the ticked games that are already in the library and can be removed, the same number as in the tooltip.
* **The save backup picker shows the game name in its title and is always shown,** even when there is only one backup (previously a single backup went straight to a confirmation). The same applies to the restore from the game card, the Library and the main window.
* **SteamGridDB: the source badge of a cover changes together with the picture** instead of after the full file is downloaded, and goes back to the previous one if the download fails.
* **The tooltip and caption of the logo option are more precise:** *Default for all new games* (the setting affects new cards, ROMs and auto-import, not the games that are already added). Translated into all six languages.

### Fixed
* **Removing a game from the library leaves no traces in Steam collections.** The shortcut id used to stay in the collections, so the game came back into its old collections when it was added again. The ids of the removed shortcuts are now purged from the collections of all profiles (Steam is already closed at that point).
* **A removed game no longer looks added until restart.** Games of launchers (*Library / Import*) and the panels kept the *already in Steam* mark after their shortcut was deleted. The marks are now recalculated at once. Steam library games from `steamapps\common` are not touched.
* **Saves of a game that is already in Steam are found under the right name.** The row of the panel and the saves buttons now use the same record as the game card (the shortcut name and App ID), so the *Presence* / *Backup* status and the backups match the card. The status of a row is updated immediately after a change of saves in the card (detector, reset, backup, restore).
* **A game whose EXE is selected directly** (not a folder) shows the file name instead of an empty relative path in the lists of found / existing EXE files and in the hint.

### Changed
* Application version is now 2.2.6.

---

## [2.2.5] - 2026-11-07

### Added
* **Shift + *Remove from library* also deletes the game from the disk.** While *Shift* is held the trash button turns red, and a click removes the shortcuts and then the game folder. The confirmation lists the folders that will be deleted (with a red warning icon), and games installed with an installer are uninstalled with their own uninstaller first: it opens in its usual window and the program waits until the removal is finished. If the uninstaller is cancelled or fails to start, the game stays in the library and its files are not touched; if it closes but the installation record remains, you are asked whether to treat the game as removed. A folder is deleted only when it is safe: it must exist, must not be a drive root, a link / junction, a Windows, Program Files or user folder, the Steam folder or a panel root, and must not contain the exe of another game that remains in the library. A folder is also kept when not all shortcuts of the game were removed. Folders that could not or must not be deleted are reported in a separate window. Without *Shift* nothing changes: game files are never touched.
* **Installed Steam games are marked in the panels.** Games in a Steam library folder (`steamapps\common`, recognised by `appmanifest_*.acf`) now get the "in library" tick and the icon that Steam itself uses for the game (or the folder icon if there is none). Previously they were not marked, because they have no shortcut.
* **Tooltips for the *Offer launchers* and *Use EXE icons* check boxes** in Settings (on the box and on its label).

### Improved
* **Long tooltips are wrapped.** All tooltips of the program now have a maximum width and break long text into a neat box (explicit line breaks are kept), instead of stretching across the whole screen. Many tooltips were shortened in all six languages (upscaler libraries, saves, batch auto-add, ROM archive and multi-disc options, the *Remove from library* button, the saves database update).
* **The folder button is drawn by the program and is exactly centered.** The folder emoji glyph had uneven side margins and sat to the right of the centre. The folder icon is now drawn in code on the pixel grid, and the *Download* and *Delete* icons on the upscaler library tiles are drawn the same way. All folder buttons in Settings and in the game card are 28 px wide with an 8 px gap, so the fields and buttons line up.
* **Icons are aligned to the pixel.** At scales such as 125% / 150% the button size becomes odd and icons were shifted by half a pixel; the drawing is now fitted to the parity of the button and the half-pixel offset of anti-aliased drawing is compensated. The optical centre of the *Restore*, *Refresh* and *Back up* icons in the Library, of the icons in the game card and of the main window is corrected.
* **The Library top bar adapts to the window width.** The layout of the groups *Emulator*, *Wrapper*, *Saves* and *Upscalers* is recalculated when the window is resized (before, it was recalculated only when the selection changed, so captions and buttons overlapped or disappeared after stretching or narrowing the window). The captions are shown for all groups at once or for none; without them the button blocks stay separate with a visible gap. The captions are transparent and no longer cover neighbouring buttons. The captions are now singular (*Emulator*, *Wrapper*) and the counter is shorter (`5/255`).
* **Changing the language updates more of the interface at once:** the tooltips of the *Libraries* and *Saves* sub-buttons, the headers of the file panels (volume name and free space) and the empty-panel messages.
* **SteamGridDB badges (*Animated cover*, *Likes*) are translated.**

### Fixed
* **Xbox games:** a shortcut that points to `<Game>\Content` is now counted as the same game folder, not as a nested folder of a shared games folder, so the game gets its tick.

### Changed
* **No removal buttons for installed Steam games.** A Steam game from `steamapps\common` has no shortcut and is removed only in Steam itself, so *Remove from library* is no longer offered for it: the trash button between the panels is hidden when only such games are ticked (with a mixed selection its tooltip counts only the games that can be removed), the item is missing from the right-click menu of such a game, and it is skipped by the *Remove from library* action, including the *Shift* variant, so its folder is never deleted.
* Application version is now 2.2.5.

---

## [2.2.4] - 2026-11-06

### Added
* **Remove from library.** A new *Remove from library* button with a trash icon appears between the panels, in place of the emulator / wrapper indicator, when no mode between the panels is active (ROMs, Wrappers, Libraries, Saves, Collections) and only games that are already added are ticked. After a confirmation Steam is closed if it is running, a backup of `shortcuts.vdf` is made, the shortcuts of the ticked games are deleted from all Steam profiles, and Steam is started again. The leftovers of the removed games are cleaned too: covers, hero, logo, wide cover and icon in `config\grid`, the hidden logo, the cover source metadata and the remembered game folder. If another shortcut still uses the same id, its data is left untouched. Game files on disk are never touched.
* **Remove from library in the context menus.** The right-click menu of a game in the file panels and the tile menu of the Library (ordinary and ROM games) have a new last item, *Remove from library*, with a red trash icon of the same size and alignment as the other icons. In the panels it is shown for games that are already in the library: it removes the game under the cursor (even if it is not ticked) or, when several games are ticked, all of them (*Remove from library, checked games (N)*); the ticks of the other games are kept. In the Library it removes the shortcut of the tile or of all ticked tiles, and the main window re-reads the panels when the Library is closed. The item is translated into all six interface languages.
* **Quick letter search in drop-down lists.** Typing letters in an open list jumps to the first item that starts with them (a pause of more than a second starts a new search); repeating one letter steps through the items on that letter. Only the highlight and the scrolling move; the field changes on *Enter* or a click.

### Improved
* **The *Collections* button has an accent frame** in the active state, like the *ROMs* / *Wrappers* switches and the other buttons.
* **Buttons stay in the "active" look while they are unavailable because of a move or a panel refresh** (blue frame and icon) instead of turning grey, so the bottom bar does not flicker.
* **The tooltips of the *ROMs* and *Wrappers* switches are shorter** in all languages.
* **Game card: an icon taken from the EXE is handled consistently.**
  * The icon saved for an already added game is shown as it is and is no longer replaced by the EXE icon when the card is opened; the EXE button replaces it on request.
  * The icon is replaced after a change of the EXE only while the slot really holds an EXE icon; a source chosen by hand (Steam, SteamGridDB, your own file) is kept.
  * The folder badge now means only "added by hand from a file": for an EXE icon the badge is hidden and the pressed (highlighted) EXE button shows the source.
  * The "icon from EXE" mark is saved with the cover sources, so the state survives a restart of the card.

### Changed
* Application version is now 2.2.4.

---

## [2.2.3] - 2026-11-05

### Added
* **Cancel for the folder size calculation.** While sizes are being counted (*Space*, *Alt+Shift+Enter* or sorting by *Size*), the bottom *Library* button turns into *Cancel calculation* and the other bottom buttons are hidden. A click stops the count at once, even inside one huge folder. A cancelled sort by size is not applied: the list goes back to sorting by name. If the bottom button is busy with a move, batch adding or import, it is left as it is.
* **Game cards while games are being moved.** Cards of games that are not part of the move can be opened and saved during the move (also *Add to library* from the right-click menu). Writing to Steam is postponed: Steam is not closed, and everything is applied with one restart after the move; collections picked in such a card are written after the move too. A game that is being moved shows *This game is being moved right now...* instead of a card, and the other items of the right-click menu are unavailable until the move ends.

### Improved
* **The window stays responsive during a move.** The program no longer "freezes" while files are copied and counted. The progress is taken from the bytes that robocopy has really written instead of scanning the copy folder again and again, and the waiting loop answers window messages at once.
* **The *Size* column shows the size of a moving game right away:** before the copying starts, and for the new folder as soon as the game's turn comes.
* **The panels are no longer re-read in the middle of a move,** only once when it is finished.
* **The *Library* button is disabled during a move** (the Library window cannot be opened then), and its caption is drawn in the muted colour when a bottom button is unavailable.
* **The *Collections* icon in the context menus is larger** and matches the other icons: a 2x2 grid of 24 px (5 px squares in the 16 px column) drawn on whole pixels, so it is sharp. The same icon is used in the file panels and in the tile menu of the Library.
* **Columns of the game lists follow the real width of the list:** without a scroll bar they reach the right edge, with a scroll bar - its left edge. The *Library* column is narrower and the *Name* column a little wider.

### Fixed
* **The main window did not minimize or restore from the taskbar during a move, and Windows beeped on the click.** The window stayed blocked while the program was busy with copying, and a false *Restore* right after *Minimize* brought it back. Now the window answers the taskbar at once, a blocked window is unlocked when no dialog is open, and the false restore is ignored.
* **After minimizing and restoring Settings or the Library,** clicks could go to the main window under the dialog; the dialog now blocks its owner again after the restore.

### Changed
* Application version is now 2.2.3.

---

## [2.2.2] - 2026-11-03

### Added
* **Favorite folders in the file panels.** A star button after the path field adds the current folder to favorites (the star is filled when the folder is already there; a click removes it). The arrow at the end of the path field opens the list of favorites with full paths; right-click an item to *Remove from favorites*, *Rename...*, *Move up* or *Move down* (Delete removes the selected item). Unavailable folders are marked. The list is common for both panels and is stored in `config.ini`; the path can still be typed by hand.
* **Mode columns in the file panels.** The *Size* and *Date* columns are replaced by one column that depends on the active mode: *Wrapper* (the *Wrappers* switch), *Emulator* (the *ROMs* switch), *DLSS* (*Libraries*: the version of `nvngx_dlss.dll`, or the version of the saved original for *Restore*) and *Presence* / *Backup* (*Saves*: *Found* / *Not found*, or the date of the last backup). ROM files show *Unavailable* where the action does not apply. Every mode column can be sorted by a click on its header.
* **The *Libraries* and *Saves* buttons can be pressed without ticked games.** The chosen action defines which games can be ticked: *Update* - games with upscaler libraries, *Restore* - games with saved originals, *Find saves* - any added game, *Back up* - games with found saves, *Restore saves* - games with a backup. The other check boxes are inactive, and *Select all* skips them. The bottom button shows the action and stays disabled until a suitable game is ticked. A second click on the group button cancels the chosen action. *Libraries*, *Saves*, *ROMs* and *Wrappers* exclude each other.
* **Library: *Change wrapper* button** in the top bar, right of the emulator button (with the *Wrappers* caption when there is room). It opens the same menu as the tile for all ticked ordinary games.
* **Icons in the game context menus.** The tile menu of the Library and the new right-click menu of the file panels show icons for *Open folder*, *Collections*, *Find saves*, *Back up saves*, *Restore saves*, *Update upscalers*, *Restore original upscalers*, *Change wrapper* and *Change emulator*. The emulator icon is white without a background, like on the buttons.
* **Sorting of the shortcut backup list** by a click on a column header (same style as the other tables).

### Improved
* **The *ROMs* and *Wrappers* switches are now icon buttons** with the same flat icons as in the Library; the active mode has an accent frame. The emulator icon is drawn pixel by pixel for each button size and is sharp.
* **Column widths are calculated automatically** from the header and the values; the *Name* column takes all the remaining space. The borders can no longer be dragged (also in the emulator, wrapper and backup tables).
* **Table headers:** thin dividers between columns; the active column is shown in the accent colour with a ▲ / ▼ arrow, and there is no active column until the first click.
* **The *Libraries* and *Saves* groups open on a dark backdrop** with an accent frame and a soft shadow, so they stand out from the game lists.
* **One selection colour in all lists;** the dotted system focus frame in the panels is replaced by a thin accent frame.
* **Menus use the colours of the input fields and drop-down lists.** *Launch* is a green item with a white *play* icon, and the *Launch* button of the card is green too.
* **The Library and Settings windows minimize together with the main window** (and come back with a click on its taskbar button).
* **Library toolbar buttons are 30 px wide,** so more of them fit.
* **A card of a Steam game keeps an icon added from a file** as *Local* instead of switching it back to *Steam*.

### Fixed
* **Two backup folders for one game.** The same game came under slightly different names (`Taxi Life - A City...` / `Taxi Life: A City...`, signs ®™©, commas), so its saves were split. Names are now compared by a normalised key and the existing folder is reused.
* **The *Emulator* column always showed *No emulator*** in the ROMs mode, because the shortcut `Exe` and launch options were not read.
* **A click went through a closed drop-down list** to the field under it (for example the *Launch options* field under the EXE list).
* **Black squares and "ghost" buttons** after the *Libraries* / *Saves* buttons were hidden, and a flashing extra button in the Library toolbar.
* **Actions stuck on the buttons after a panel refresh,** and check boxes that stayed grey (or active) until the first click on a panel.

### Changed
* Application version is now 2.2.2.
* Column widths of the game lists are no longer saved (the `colWidthsC` / `colWidthsD` lines of `config.ini` are ignored); `favoriteDir` lines are saved instead.

---

## [2.2.1] - 2026-11-01

### Added
* **Right-click menu for games in the file panels.** *Launch* (or *Add to library* for games that are not added yet), *Open folder*, *Collections*, *Find saves* / *Saves folder* / *Back up saves* / *Restore saves*, *Update upscalers* / *Restore original upscalers* and *Change wrapper* / *Remove wrapper* — the same as the tile menu of the Library window. If the game is ticked together with others, the action applies to all ticked games. ROM games get their own menu: *Launch*, *Open folder*, *Collections* and *Change emulator* (for the game or all ticked ROMs, plus *All games on <emulator>*), also when the *ROMs* switch is off.
* **Collections button in the main window** (above *Move game*). Pick collections for new games: the choice is put into every card, also on auto import and silent ROM adding. For games that are already added, ticks are applied with the bottom *Change collections (N)* button (Steam is closed and started again). A collection that only some of the ticked games have shows a faded tick.
* **Upscaler libraries and saves buttons in the main window.** *Libraries* (update / restore the originals) and *Saves* (find / back up / restore) work on ticked games. The bottom button shows the action and the number of games, and turns into *Cancel* while it runs. Games the chosen action cannot be applied to cannot be ticked, and *Select all* skips them.
* **Collections button in the game card** (right edge of the *Launch options* row). A drop-down with several ticks; the choice is written together with the other card changes under a single Steam restart. In batch adding the write is postponed until Steam is closed.
* **Library: *Group by collections*** (right under *All collections*). The same games laid out in blocks with a collection header; a game is shown in each of its collections, the rest go to *Uncategorized*.
* **Library: Ctrl+A** ticks all games visible now, and the tile menu has *Open folder* under *Launch*.

### Improved
* **The batch button is now *Add new games to library (N)*.**
* **Collections drop-down:** a partly ticked collection shows a count and a click removes it from all games; a new *Uncategorized* item clears the collections of the ticked games. In the card, a collection set earlier is drawn with a light square instead of a solid tick.
* **Bottom buttons of the main window do not flicker** (double buffering, redraw only on a real change); icons are drawn at whole pixels, so they are sharp. The *Libraries* / *Saves* buttons show the icon of their parent button.
* **Library: *Update upscalers*** shows the *Libraries* icon and *Cancel* while it runs; the confirmation windows for updating and restoring upscalers are removed.
* **The tooltip of *Move game* shows how many games are ticked.**
* **Mass collection lookup is faster:** `shortcuts.vdf` is parsed once, not for every game.
* **Menus of the *Saves* buttons in the card** use the dark style of the program and open inside the card.
* ***Change emulator* only works for ROM games that have an emulator, and the wrapper button is hidden when ROMs are ticked.**

### Changed
* Application version is now 2.2.1.

---

## [2.2.0] - 2026-10-31

### Added
* **Launch wrappers (Virtual Desktop and similar).** A wrapper is a program that starts an ordinary game: the shortcut gets `Exe` = wrapper and arguments from a template (`{game}` is the game path, `{args}` your launch options). Managed in *Settings → Wrappers* (known presets included).
  * **Card:** *Wrapper* tick with a dropdown right of *Launch options*; the choice is saved in the shortcut and restored on reopening.
  * **Main window:** a *Wrappers* switch under *ROMs* (only one of the two can be on); batch-added games go through the active wrapper, and already added ticked games can be switched to it.
  * **Library:** a *Wrappers* filter with a tick per wrapper, and right-click *Change wrapper* / *Remove wrapper* for one or all ticked games. ROMs and `SCLauncher.exe` games are not touched.
* **Steam collections in Library / Import.** A collection dropdown right of *Filter* (*All collections*, *Favorites*, *Hidden*, your collections, *Uncategorized*) and a right-click *Collections* window with check boxes (a square means only some games are in it). The program closes Steam, writes `localconfig.vdf` and `cloud-storage-namespace-1.json` (the last 10 backups are kept) and starts Steam again. Collections that exist only as shortcut tags are recognised and the tag is removed on unticking.
* **Multi-disc games (m3u).** New *Multi-disc (m3u)* tick in the emulator profile (on by default for RetroArch, DuckStation, Mednafen, Flycast, BizHawk). Discs named `(Disc 1)`, `[CD2]` are found and offered as one m3u entry; in the ROM card a *Multi-disc* tick and a *Discs...* window (add, remove, reorder) allow building the list by hand. m3u files are stored in `%AppData%\Steam Commander\m3u` and their paths are rewritten when the discs are moved.
* **"Open on startup" setting:** *File panels* or *Library window*.
* **Column widths of the game lists are remembered** in `config.ini`.
* **Badges under SteamGridDB chooser tiles:** animated cover, author comment (text in the tooltip) and likes count; the `#N` numbers are removed.
* **New emulator presets with launch arguments** (DuckStation, PPSSPP, mGBA, Mesen, MAME and others) and the DOS platform with DOSBox, DOSBox-X and DOSBox Staging.

### Improved
* **Batch adding while Steam is running no longer closes Steam at the start;** it is restarted once at the end.
* **RetroArch core extensions are used when a ROM is picked:** files the core cannot open go last and are not chosen automatically, also inside archives.
* **A card of an added game opens as the game was added** (ROM or ordinary), regardless of the *ROMs* / *Wrappers* switches.
* **Main window layout:** wider panels, icon-only *Move* and *Refresh* buttons, new default column widths.
* **EXE icons** are taken from Explorer when the file has none, instead of the blue Windows placeholder.
* **Smoother Library scrolling** (no shifted or overlapping rows; toolbar recount during search at most every 3 s). WebM thumbnails in the chooser no longer get a player placeholder.

### Fixed
* **Console windows flashing** when `curl.exe` / `taskkill.exe` ran with no visible console.
* **The developer's logo position of a new game was not written on the first add.**
* **"Invalid parameter" error** when a tile with an animated cover was shown.
* **Selection stayed on games hidden by a filter,** causing wrong collection changes.
* **The card lost activity** after switching windows, and the logo preview was not redrawn.
* **Library window start mode:** the library could stay behind other windows.
* **The diagnostics log was written to the `powershell.exe` folder** when started as `.ps1`.

### Changed
* `anim_debug.log` is no longer written.
* Application version is now 2.2.0.

---

## [2.1.8] - 2026-10-27

### Added
* **Own dropdown list for the EXE, emulator, core and ROM fields in the game card.** The system list draws its scrollbar itself, so it could not be recoloured without white flashes. The list is now a separate window of the program with a thin scrollbar in the style of the interface (thumb highlight on hover and while dragging). It supports the mouse wheel and the keyboard (arrows, PageUp/PageDown, Home/End, Enter, Esc, F4 and Alt+Down), opens upwards when there is no room below, and closes on a click outside, when the card is moved, resized or loses focus. A field with one item or less has no arrow and does not open, as before.
* **A repeated click on the active cover source button refreshes the data.** Clicking *Steam* or *SteamGridDB* when it is already selected requests the data of the current game again (covers, background, logo, region), the same as switching to the other source and back. The Steam App ID or SteamGridDB ID is kept if the title was not changed by hand; if it was, the usual search by title is made. Not available for ROMs.

### Improved
* **The EXE, emulator and core lists look like the other lists of the program** (for example in the settings). The closed field is no longer filled with blue: the blue highlight is only on the row under the cursor in the opened list. The text is drawn the same way as in the settings (left indent 12 px, centred vertically, long paths are cut with an ellipsis), the icons in the EXE list are 16 px, and the border of the list uses the colour of the interface border.
* **The opened list has no half-cut row.** Its height is now a multiple of the row height, so the first and the last rows are always shown whole.
* **The mouse cursor over the active cover source button is a hand** (not for ROMs), as the button can now be clicked again to refresh the data.

### Fixed
* **A common folder with games was shown as an added game.** If a panel showed a folder such as `D:\Games`, which only contains the folders of games (`D:\Games\Game 1`, `D:\Games\Game 2`), it got the green check mark and a game icon only because the executable of an added game lay somewhere inside it. Such folders now stay ordinary folders; the check mark and the icon are given to the real game folders. A top-level folder is treated as a common one when the shortcuts (including paths from the launch options of emulators and launchers) lead into two or more different subfolders, or when the game folder saved by the program is deeper than this folder. A folder with an executable or a ROM directly inside is still a game folder. When only one game was added from a common folder and its folder was not saved, the folder can still be marked.

### Changed
* Application version is now 2.1.8.

---

## [2.1.7] - 2026-10-26

### Added
* **Mark of the default logo scale on the slider.** While the shared "default for all games" value is on (the lock is pressed), a small triangle above the *Logo size* slider shows its scale, as on the sliders in Steam settings. The mark stays on every card even when the lock in that card is released by a new scale or position, and disappears only when the lock is released on purpose and the shared value is turned off.
* **The default logo position is blue while dragging.** Of the five Steam position marks shown when you drag the logo, the one that is the shared default (lock pressed) is drawn blue instead of green, so it differs from the green mark the logo will snap to; it turns brighter blue when the logo is about to snap to it.

### Improved
* **Switching the cover source in the card now sets the logo position of that source** (when the lock is not pressed). SteamGridDB: the standard position, bottom left, 50/50. Steam: the position and size set by the game's developer, and the standard one if there are none. With the lock pressed the shared default stays. Before, the logo kept whatever position it had before the switch. Note: an unsaved manual change of the logo is reset by the switch, and for a game that has its own saved position, switching back to Steam shows the developer's position, which is written if you save the card.
* **A new game with Steam covers gets the developer's logo position** when its card is opened and the lock is not pressed (if the shared default is on, it is used as before). Licensed games, ready shortcuts and ROMs are not affected.
* **Adding games in a batch with Steam covers writes the developer's logo position** for each game when the shared default is off. If the developer has set none, nothing is written and Steam uses its own. With the shared default on, it is written to every game as before.

### Changed
* Application version is now 2.1.7.

---

## [2.1.6] - 2026-10-25

### Added
* **"My own covers" filter in the SteamGridDB chooser** (*Types and tags* menu). It shows or hides the tiles you added yourself with *Choose your own*; hidden tiles do not take a place in the grid. When you add a new image while the filter is off, it is switched on again so the new tile is not lost.
* **The "Adult content" filter is always in the menu.** Before, it appeared only when adult covers were allowed in advance. Adult options are not requested during normal loading; when you tick the filter, the pages are requested again from the beginning (options already received are skipped by id), so the filter works without restarting the chooser.
* **Names of cover styles in all interface languages.** *Alternate*, *Blurred*, *White logo*, *Material*, *No logo*, *Official*, *White*, *Black* and *Custom* are now translated (Русский, English, 简体中文, Español, Português (Brasil), Deutsch); the list used to contain only five styles in English.

### Improved
* **SteamGridDB works on PCs where `curl.exe` cannot connect.** On some PCs the name resolution of `curl.exe` gives it an unreachable Cloudflare address, although other addresses of the same host work. The program now finds working IPv4 addresses itself (DNS through .NET and a TCP 443 check) and passes them to curl (`resolve=` lines in a config in `%TEMP%\SteamCommander_curl`, valid only for the program's own processes). The check runs in the background at start, again after failures and every 10 minutes; its result is written to the diagnostics log when it is on.
* **The site list of covers is requested through `curl.exe` first.** `curl.exe` tries all addresses from DNS, so one dead Cloudflare address no longer breaks the request. The .NET request waited about 21 s on such an address and did not reach a working one, so the site covers dropped off and the slower API v2 list was used.
* **Own tiles in the chooser are placed in a better order.** A tile added by hand now goes right after *Choose your own* (newer above older); when several files are chosen at once they keep their order. The automatically taken EXE icons stay after your own images, before the SteamGridDB options.

### Fixed
* **One failed `curl.exe` request switched all SteamGridDB requests to .NET until the program was restarted,** and each request then waited about 20 s. The "through .NET" mode now expires after 2 minutes.
* **Own tiles and the *Choose your own* tile are kept when the SteamGridDB options are reloaded** (for example after changing filters or loading adult options), instead of being cut out of the list together with the old options.

### Changed
* Application version is now 2.1.6.

---

## [2.1.5] - 2026-10-24

### Added
* **Animated covers.** GIF, APNG and animated WebP covers are now supported everywhere. In the game card the vertical, horizontal, hero and logo slots play the animation; in *Library / Import* tiles with an animated cover play it too; in the SteamGridDB chooser animated options play in their tiles. Frames are decoded in the background in small portions, a few files at a time (2 to 8 in parallel, depending on the number of processors), so windows and cards open at once and the animation starts a moment later; only tiles that are actually visible are decoded, and the playback speed equals the speed in the file. The cover file itself is never changed and goes to Steam as it is. The logo in the background-composition mode stays static.
* **WebP support.** GDI+ cannot read WebP, so the program downloads the libwebp tools (Google, BSD) once into `%AppData%\Steam Commander\libwebp`, the same way it already does for 7-Zip. Until they are available, WebP options stay hidden as before. Static WebP files are now accepted as covers and custom images (*Choose your own* also accepts `.webp` and `.apng`).
* **Sorting and filters in the SteamGridDB chooser.** Sort: *Highest score*, *Newest first*, *Oldest first* and, for ROMs, *ROM platform first*. Filters, as on steamgriddb.com: *Dimensions*, *Styles*, *Languages*, *File type* and *Types and tags* (static, animated, humor, adult content, epilepsy), with *Reset filters* and a message when nothing matches. The menus stay open while you tick several items, and a button with an active filter is highlighted. Global sorting and filters first load all remaining pages.
* **Endless scrolling in the chooser.** Before, only the first 40 options were shown. Now all loaded options are shown in portions while you scroll down, and when they run out the next SteamGridDB page is loaded (48 options per page, like on the site).

### Improved
* **The "most popular first" order now matches steamgriddb.com.** The program takes the lists from the site's own search endpoint, so the order is the same as *Highest Score* on the site. If the site does not answer, the previous API v2 list is used, so it is never worse than before. A single failure (for example a Cloudflare 403) now disables the site order for 3 minutes only, not until the program is restarted, and a list taken from API v2 is not cached for long. Backgrounds and logos get a second page, because the first 48 of a popular game are often almost all animated.
* **ROM covers look through all pages of the site,** not only the first two: the covers of the ROM's platform come first, and inside the group the most popular one is first.
* **One chooser for every source.** The SteamGridDB and Steam sources of the card use the same code for the list of options, format filters, animated covers and loading on scroll. For the Steam source the SteamGridDB Game ID is found by the Steam App ID automatically.
* **Thumbnails in the chooser load faster and more reliably.** No more than 8 downloads run at once, strictly in order (#1, #2, ...); a failed thumbnail (a drop, 429 or 5xx from the CDN) is retried up to 3 times with a growing pause. WebM thumbnails of animated covers get a placeholder, and the full animated file is downloaded when the option is chosen.
* **Faster start and smoother lists.** Compiled C# blocks are cached as DLLs in `%LOCALAPPDATA%\SteamCommander\typecache` (rebuilt automatically when the code changes, any cache error falls back to the usual way); `shortcuts.vdf` is read faster; the installed Steam games (`appmanifest_*.acf`) are read without a pipeline for every file; row icons of the panels are warmed up in small portions only while you are not scrolling.
* **One look for scroll bars.** Every window now uses the thin rounded scroll bar of the cover chooser (without a track and arrows). Lists are as high as a whole number of rows, so no empty dark strip is left under the last row.
* **The chooser window.** *Choose your own* is the first tile, then the automatically taken EXE icons, then the SteamGridDB options. The *Cancel* button is removed: the window closes with the cross or Esc. Tiles are laid out once per frame, so the mouse wheel and dragging do not jerk.
* **Animated covers in `config\grid`.** The real format of a cover file is detected by its signature. Steam looks only at `.png` and `.jpg` names, so animated GIF, WebP and APNG are saved under the `.png` name (as the SteamGridDB plugin for Decky does), and files of the same slot with other extensions are removed so that an old cover is not shown.

### Fixed
* **Slots stayed empty ("4 of 5").** A background, logo or icon that came first in a format the program could not show was downloaded but not put into the slot; the unsupported formats are now filtered out for all kinds of covers, and the most popular horizontal covers (branded ones) are no longer lost.
* **A failed cover download left the slot empty.** The download is now repeated once another way (curl with retries, then `Invoke-WebRequest`), and the thumbnail stays in the slot meanwhile.
* **Closing the chooser during a page request** could hang the window for up to ~20 s; the request is now interrupted.
* **The chooser window layout.** After the window was stretched, the tile panel, the scroll bar and the button went beyond the right and bottom edges.
* **Focus jumped to the first DLSS list** after the cover region buttons of the card were locked and unlocked.

### Changed
* Application version is now 2.1.5.

---

## [2.1.4] - 2026-10-22

### Added
* **The fastest Steam CDN mirror is chosen automatically.** Steam serves the same images through several mirrors (akamai, fastly, cloudflare), and the fastest one differs between users and changes over time. At startup the program downloads 256 KB of the same file from each mirror in the background (`curl.exe`, the window is not blocked), sorts the mirrors by time and remembers the order in `config.ini` (`steamCdnOrder`, `steamCdnProbeUtc`). The check is repeated no more than once in 6 hours and also after a slow or failed cover download. The current leader is not replaced by a mirror that is less than ~30 % (+50 ms) faster, so the order does not jump around; if no mirror answers (no network), the previous order is kept.
* **The current CDN mirror is shown in the status line of the card** (`... · CDN: akamai`).
* **Launch options are passed when a Steam game is launched from the card.** The *Launch* button now starts a Steam game with the text of the *Launch options* field (`steam://run/<AppId>//<options>/`); without options it works as before.

### Improved
* **Covers of a game load much faster when a CDN mirror is slow.** The four images (vertical cover, header, background, logo) are downloaded at the same time, one `curl.exe` per file; if a file does not arrive, the next mirror is tried in rounds. The mirror that really delivered files is remembered and tried first next time. Before, images were downloaded one after another through up to three mirrors, and a card could wait 15-60 seconds.
* **A Steam PICS failure no longer stalls the card.** A failed request to `api.steamcmd.net` is remembered: for 45 seconds after a network failure and 5 minutes after "no data for this game", the same request is not repeated by the capsule, language, icon and logo-position lookups, so each of them no longer waits for its own timeout. The request timeout is 15 s instead of 20 s, and the second attempt through .NET runs in the background (8 s) instead of blocking the window for another 15 + 20 s.
* **The *Launch* button of the card starts what is shown in the card right now,** without saving it first: the selected EXE or emulator, the ROM and the *Launch options* field. For a ROM with archive extraction it goes through `SCLauncher.exe`, like when saving. The button is now available for a ROM that is not added yet, and the status line shows what exactly was started.

---

## [2.1.3] - 2026-10-21

### Added
* **Update of Steam shortcuts when an emulator profile changes.** After you change the path, the arguments, the extensions or *Extract archives* of an emulator, the program finds the shortcuts that use it and asks once whether to update all of them (Steam is closed and started again; launch options edited by hand in game cards are replaced). Shortcuts that would not change are not offered. Closing the question with the cross or Esc returns to the emulator window with the values already entered; shortcuts that could not be updated are listed in the status line.

### Improved
* **Windows no longer flash white rectangles.** Every window of the program is now fully drawn before it becomes visible, including the main window under the splash screen, Settings and Library.
* **The system open / close animation is switched off for overlay windows** (Settings, Library, cards, dialogs), so closing them no longer looks like minimising.
* **The main window no longer steals focus** if you switched to another program while the program was loading.
* **New logo size slider in the game card,** in the Steam style: blue fill up to a round white thumb; the thumb follows the cursor smoothly and is aligned with the neighbouring buttons.
* **Even gaps for check marks.** In Settings the check marks of *Steam folder*, *Profile*, *SteamGridDB* and *Steam* keys are 6 px from their fields, and the saves check mark in the game card is 6 px from the *Folder* button, exactly like the check marks of *Title* and *Launch*.

### Fixed
* **Archive formats were lost in the emulator's list of extensions.** With *Extract archives* on, the archive formats are now always saved with the profile, even if the *Extensions* field was edited by hand afterwards; when the option is switched off in an already saved profile, they are removed again. Duplicates are dropped, and commas, semicolons and spaces are accepted as separators.
* **The *Saves* buttons were shown on launcher tabs** of the library, where they do nothing; the caption and all three buttons are now hidden there.

### Changed
* Application version is now 2.1.3.

---

## [2.1.2] - 2026-10-20

### Added
* **Saves search without launching games.** New magnifier button in the *Saves* group of the *Library / Import* toolbar finds the saves of the ticked games (database, emulators, Steam Cloud, heuristics) and remembers them. Games with several locations are shown in one window with check boxes; a report is shown at the end.
* **Actions without a selection.** With no games selected, *Update upscalers*, *Back up* and *Find saves* apply to all games of the current list.
* **Upscalers and saves in the tile menu.** The right-click menu now has *Find saves*, *Update upscalers* and *Restore original upscalers*, for one game or for all ticked ones.
* **Green check mark in the game card** when the saves of the game are found.
* **Saves are searched when a game is added** to Steam, without launching it.

### Improved
* **The saves detector in the card works without launching the game;** launching is offered only if nothing is found.
* **Cleaner list of save locations:** neighbouring files and folders are merged into their common folder.
* **Bulk backup and restore no longer make the window freeze.**
* **The library button is plain text:** *Library / Import / Saves / DLSS Swap*; the launcher icons are removed.

### Fixed
* **The check mark did not appear for saves in junction or OneDrive folders.**
* **The buttons of the card were not refreshed when it opened.**
* **An empty database folder stopped the heuristic search.**
* **An empty line without a path appeared in the detector window.**

### Changed
* Application version is now 2.1.2.

---

## [2.1.1] - 2026-10-18

### Added
* **Backup and restore of game saves.** New **Saves** group on the *Library / Import* toolbar with **Back up** and **Restore** buttons for the ticked games. Save locations come from the official Ludusavi database plus the known paths of emulators. If the saves did not change since the last backup, no new archive is created. Before a restore the current saves are put into a `pre-restore` safety archive; when a game has several backups, a picker lets you choose one. A table report shows the result for every game (*Created* / *Restored* / *Unchanged* / *No saves* / *No backup* / *Error*).
* **Saves for a single game.** The game card has a **Saves** group of four icon buttons: open the saves folder, detect saves, back up, restore. The same actions (*Saves folder*, *Back up saves*, *Restore saves...*) are in the right-click menu of every tile in *Library / Import*.
* **Saves detector.** The magnifier button in the card first looks the game up in the database; if nothing is found, it can launch the game, watch the files it creates and offer the most likely locations. The ticked locations are remembered for the game (the button turns green), and its right-click menu can detect again, track a game launch or reset the saved result.
* **Saves section in Settings** with the state of the saves database, an **Update** button (downloads a fresh Ludusavi database; nothing happens if it is up to date) and the common backup folder.
* **Launch button in the game card.** A button with a play icon, the same size as the *Browse* button, stands next to the EXE button (next to the ROM button in ROM cards) and starts the game: Steam games through Steam, shortcuts, launcher games and ROMs through their own executable and launch options. For a ROM it uses the saved library entry, so it is disabled for a ROM that has not been added yet.
* **Launch in the tile menu.** The right-click menu of every game and ROM in *Library / Import* now starts with **Launch**.
* **Full paths in the saves picker.** Hovering a location in the *Saves detector* window shows its full path in a tooltip, and the right-click menu **Open folder** opens it (a file is shown selected in Explorer) so you can check whether the save files are really there.

### Improved
* **New sharp icons on the save buttons.** The magnifier, floppy disk and restore buttons in the card, and the backup / restore buttons in the library (a larger variant), are drawn by code instead of emoji and symbol fonts, so they stay crisp at any scale and match the other icon buttons. The library *Refresh* button uses the same two-arrow icon as *Update upscalers*, and the library's upscaler restore button uses the restore icon.
* **Cover paths are cached more precisely.** The cache entry of a game is invalidated only by changes to the files of that game (`config\grid`, `librarycache`, `appcache\librarycache`), not by any change in the shared folders, so editing one card or starting Steam no longer makes the covers of the whole library be searched again.
* **Buttons stay in place while covers load.** The EXE button and the eye button no longer disappear during loading; they stay on top of the spinner and are only disabled.
* **Group captions in the library toolbar** (*Emulators*, *Saves*, *Upscalers*) make the button groups easier to tell apart.

### Fixed
* **Tiles at the end of a long list disappeared** in a narrow library window with hundreds of games, because Windows does not draw child windows beyond ~32 767 px of height. A tall grid is now split into several sections laid out one under another; far sections are hidden. Short grids use one section as before.
* **The Steam restart button in the library no longer breaks the grid.** It is an overlay strip over the bottom of the list, so showing or hiding it does not change the list size or recalculate the columns.

### Changed
* `SCLauncher.exe` is regenerated automatically (helper version 36).
* Debug log files are no longer written.
* Application version is now 2.1.1.

---

## [2.1.0] - 2026-10-17

### Added
* **The logo position set by the developer in Steam is used.** For a licensed game with no saved position, the card takes the official position and size from Steam (PICS `logo_position`) instead of the fixed "bottom left, 50 %".
* **More places to look for the vertical cover.** If the usual one is missing, the program tries all capsule links from PICS (`image2x` / `image`, interface language, English, any other) on all three Steam CDN hosts, the standard file names, and the local Steam client cache.

### Improved
* **The logo scale is shown correctly when the logo frame is not square.** For example, with a width of 38 % and a height of 100 % the slider now shows the equivalent scale instead of the width only; the saved position is not changed.
* **Logo defaults in cards of games already in Steam.** The *default for all games* value is applied only to games not added yet. For added games the real position from Steam is shown, the lock is not turned on when the card opens but still works (it makes the current position the new default), and it turns on by itself when the position and scale equal the default.
* **Changing the cover language is cleaner.** The old logo is hidden while covers load, all covers are applied at once, and the previous logo is restored if the new one cannot be downloaded.
* **Local Steam covers are searched in hashed subfolders** (`appcache\librarycache\<appid>\<hash>\`) as well, in the card and in the library.

### Fixed
* **The vertical cover stayed empty although it exists in Steam.** Only one capsule link was tried; if that file was missing on the CDN (for example the Russian one), nothing was shown. See the new fallbacks above.
* **The progress bar of a move jumped to full at once** with `robocopy`, which pre-allocates the file. It now counts the bytes actually written.

### Changed
* **The search source switch is the segmented control `[ Steam | SGDB ]` again** instead of a single toggle button.

---

## [2.0.9] - 2026-10-16

### Added
* **Upscaler libraries are updated when a game is added.** New **Update on add** tick in *Settings → Upscaler libraries* (off by default). When a game is added to Steam (manually, from a card or by auto-import), DLSS / FSR / XeSS / XeLL in the game folder are replaced with the versions selected in the settings (or the newest downloaded ones). A file that is already the same version or newer is not touched, the original is kept as `.sc_orig`, and a failure never blocks adding the game. ROMs are skipped. The setting is stored in `config.ini`.
* **A full report for "Update upscalers" and "Restore backups".** Instead of a plain message box, a resizable window shows a short summary and a table of *all* processed games: game, result (*Done* / *Unchanged* / *Not found* / *Error*) and the libraries or the error text. Errors are listed first; rows can be selected and copied.
* **Steam framing button in the *Background & logo* preview** (left of the eye). It shows the background the way the Steam client does: the top part hidden under Steam's top bar is darkened and blurred, and the tail below the sharp part is blurred and fades into the window colour. Off by default (the whole background is drawn, as before); the choice is saved in `config.ini` and applies to all cards.
* **Position marks while dragging the logo.** Green marks show the five Steam positions (corners on the left, bars at the top / bottom centre, a square in the centre); the one the logo will snap to is brighter and thicker.
* **Size of the ticked games by panel.** Pressing Space now shows the size separately for the left and right panel with the drive letter and the number of ticked games, plus a total when both panels have ticks: `Left (C:) 20.1 GB (2) · Right (D:) 4012.5 GB (141) · Total ...`.
* **Hint in the status line of the main window.** It explains that games are ticked to add them to the library or move them, and after you tick something it suggests pressing Space to calculate the size. It is replaced when the ticks or a folder change and never overwrites the status of a move, an import or an error.

### Improved
* **The logo position and size in the card match Steam more closely.** The logo area is now calculated from the sharp upper part of the hero image (the top ~74 px at 1635 px width are hidden under Steam's top bar), with the margins and the size reference measured from Steam at 50 % and 100 %. The constants are kept in one place so they are easy to adjust.
* **Snapping the logo to a position is more predictable.** The column (left / centre) and the row (top / centre / bottom) are chosen separately, and the vertical thresholds cannot shrink below a share of the visible area. Before, a large logo covered almost the whole area, the centres of several positions coincided and the choice looked random and did not match the highlighted mark.
* **Icons of the eye, lock and Steam framing buttons are drawn by code** instead of Segoe MDL2 Assets glyphs, so they look the same in every Windows version (no empty squares where the font is missing), stay sharp and follow the screen scale. A hidden logo now also highlights the eye button with the accent colour.
* **The emulator picker remembers its page.** While the program is running, it opens on the page where you chose an emulator last time instead of the first one.
* **The status of the *Upscaler libraries* section** is shown in brackets right after the section title, and the freed place in the button row is used by the *Update on add* tick.

### Fixed
* **`config.ini` could be damaged if saving was interrupted** (disk, permissions, antivirus). The settings are now written to a temporary file and swapped in, so the previous file stays intact on failure; a direct write is used only as a fallback. Save errors are written to `config_error.log` next to `config.ini` (the log is restarted when it grows over ~512 KB).
* **"Cannot move" was reported misleadingly.** When the ticked games do not fit, the status now shows the total size and how much space is missing, taking into account that moving in both directions frees space on the other drive (*Cannot move. Ticked: ... Short by ...*). Before, it showed only the part that would fit or the shortage of a single game.

### Changed
* The messages about the size of the ticked games no longer repeat the number of games (it is shown per panel now); the texts are updated in all six languages.
* Application version is now 2.0.9.

---

## [2.0.8] - 2026-10-14

### Improved
* **Refreshing the panels is faster.** The "already in Steam" map is cached (by the panel folders and the size / date of `shortcuts.vdf`) and is not rebuilt when nothing has changed. Switching the ROMs mode or the emulator keeps the current map instead of rescanning `shortcuts.vdf`. Cleaning up `cover_sources` of games that were removed from Steam now runs in the background shortly after the refresh, so it no longer delays the panels.
* **Folders with thousands of ROMs no longer freeze the window.** The panel contents are read with a direct directory enumeration instead of `Get-ChildItem` with array appends, and the window shows the wait cursor while the panels are being refreshed.
* **Library / Import is smoother.**
  * Tiles of every tab (Steam, Epic, ...) are kept, so switching between tabs no longer rebuilds them from scratch.
  * A tab is always built in portions: the visible screen first, the rest after the window is shown, so a tab or filter change on hundreds of games does not block the window.
  * Loading of tiles and covers is paused while you scroll or hold a mouse button, so scrolling no longer stutters.
  * The search and the filters also work while a tab is still being filled; the Steam tab is rebuilt after a refresh.

### Fixed
* **The icon source badge was wrong when a saved game was opened.** If the icon of a game in `config\grid` was taken from its EXE, the card still showed the *Steam* badge. The badge now matches the real icon (*Local*).

### Changed
* Application version is now 2.0.8.

---

## [2.0.7] - 2026-10-13

### Added
* **Quick emulator switch for ROMs already in Steam.** Right-click a ROM tile in *Library / Import* → **Switch emulator** (or **Switch for all "X" games**); no card is needed, only `Exe`, the working folder and the launch options change, while the title, covers and icon stay. Works for all ticked ROMs, asks for confirmation if the ROM extension does not fit the new emulator, and opens a core picker with search for RetroArch. The same is available from the *Switch emulator* button of the library toolbar and from the main window (in ROMs mode, when only games already in Steam are ticked, the main button switches them to the emulator chosen under *Refresh*).
* **Steam restart mode (Settings):** *Automatically* (as before) or *Manually*. In the manual mode the program asks you to close Steam, writes `shortcuts.vdf` and writes it again after Steam exits (Steam overwrites it from memory when it quits). A **Restart Steam** button on the main window restarts it for you.
* **Filter by emulator in Library / Import:** a tick for the ROM games of each emulator, **Undetected** for ROMs with an unknown emulator, and **Hide all**.

### Changed
* The *Filter*, *Select all* and *Deselect all* buttons of the library are icons now. The right mouse button no longer opens a card or ticks a tile (it opens the ROM context menu).
* The emulator dialog and the Settings window are aligned (28 px fields and folder button).
* Moving games, adding games and saving a card respect the Steam restart mode.
* Application version is now 2.0.7.

### Improved
* The ROM context menu opens at once, and the launcher filter no longer freezes the library (launcher games are indexed by path once).

### Fixed
* **ROMs with an `.ico` icon had no icon in the panels** (the archive placeholder was shown) although the icon was present in Steam, in the card and in `config\grid`. The panel now reads icons the same way as the card (by content, not by extension) and tries the neighbouring `<appid>_icon.*` files if one cannot be read.
* ROM shortcuts without an icon in `config\grid` take it from the Steam client cache (`appcache\librarycache`).
* ROMs inside a game folder (Switch, Wii U) are marked correctly: separately added ROM files get the "in library" tick, not the folder.
* A logo hidden with the eye could be lost after saving. A copy is now kept in `%AppData%\Steam Commander\hidden_logos`, so the logo can be switched back on when the card is opened again.
* The default logo position and size apply at once when the lock is pressed.
* Changes waiting for Steam to close are no longer lost when the program is closed.

---

## [2.0.6] - 2026-10-11

### Added
* **A logo hidden with the eye button is no longer saved to Steam.** Before, the eye only hid the logo in the card preview, and `<id>_logo.png` was still copied to `config\grid`. Now, if the logo is hidden when you press *Add* / *Save*, the file is not left in Steam: it is removed from `config\grid` of all Steam profiles (for an edited shortcut, under both the old and the new id after a rename; for a licensed game, the custom logo is removed and Steam falls back to its own). Works for a new shortcut, an edited shortcut and a licensed game, including ROMs opened in the card. Toggling the eye counts as a change of the card, so saving works even if nothing else was touched. Silent import and batch adding have no eye and behave as before: they only use the "default for all games" lock.
* **A game in SteamGridDB is found by its Steam App ID.** When the card title is localized (for example a Steam region name), SteamGridDB knows the game under the original name and the search by the localized title found nothing. Switching the source to SteamGridDB now first looks the game up by the Steam App ID and keeps the title in the card unchanged. For a game added earlier, whose SGDB ID is not saved, the ID is resolved by name when you click a cover slot and is put into the SGDB ID field.

### Changed
* **"Default for all games" is now a lock button instead of a checkbox.** It has the same size and look as the eye and stands next to it in the row under the preview: *open lock* = off, *closed lock on the accent colour* = the logo position and size are saved as the defaults for all cards, ROMs and import. The old checkbox label is now the first line of the tooltip. The bottom row of the slot (label, eye, lock, slider) is centred in the free strip under the preview.
* **Moving games no longer keeps Steam closed during the copy.** `shortcuts.vdf` is not touched while files are being copied, so it always points to existing files and no rollback is needed. Steam is closed once, at the end, and only if at least one game was actually moved; the shortcuts of the moved games are fixed in one pass, then Steam is started again.
* **Battle.net games are launched by the client.** The shortcut sends the launch command to Battle.net (like the *Play* button), so Hearthstone and other games log in through the Blizzard service. If the client was not running, it is started first and the command is sent after about 12 s; the command is repeated up to 3 times every 25 s until the game appears. A direct start of the exe is only a fallback, after 75 s. `SCLauncher.exe` is regenerated automatically (helper version 35).
* Application version is now 2.0.6.

### Improved
* **Cover thumbnails download in parallel.** All images of a game (cover, header, background, logo, icon) are downloaded at the same time, one `curl.exe` per file, and each thumbnail appears in its slot as soon as its file is ready. Before, the files were downloaded one after another and their delays added up (a full set took about 10 s). The whole download is limited to 55 s, and a switch of the source or closing the card stops all running downloads.
* **SteamGridDB requests (grids, heroes, logos, icons) are sent together** instead of one by one for a game by Steam App ID and by SGDB ID, so their delays no longer add up. The `curl.exe` connect timeout is 5 s instead of 8 s.
* **SteamGridDB works for users whose `curl.exe` cannot reach `www.steamgriddb.com`.** After the first failure of `curl.exe` the requests go through the built-in .NET client (the mode is shared by all threads); if .NET stops reaching the server too, requests start with `curl.exe` again.
* **The loading animation of the thumbnails starts at once** when you switch the source (Steam / SteamGridDB), not after the network search of the game. If the search finishes without starting the loader (nothing found, error), the spinners are removed and the placeholders are shown.
* **Switching back to Steam from SteamGridDB** restores the remembered Steam App ID, the cover region and the title (including a localized one) if you did not edit the title yourself, with no search by name. The highlighted region button matches the region that was really loaded.
* **For a game already in the library, the full list of cover regions is loaded in the background right after the card opens** (when it is not saved in `cover_sources`), not by a click on the single button. Without a network the list stays pending and the click on the button retries.
* In the switch of the SGDB title the dropdown of title variants is filled after the covers are shown, so the covers and the *Add* button are no longer delayed by the search.

### Fixed
* **The progress bar of a game move was frozen at 100 % and reset while files were still copying**, and the percentage was rounded up before the move was finished. The percentage is now rounded down and cannot reach 100 % until the file is done; the progress bar is not hidden while the move is in progress. The size of the games to move is counted with a faster function.
* **The error window when adding an emulator no longer shows a debugging text** (exception text and script position); it shows the normal message again.
* Temporary timing code of the library opening (`Write-Tm` and counters) is removed; it only slowed the library down.

---

## [2.0.5] - 2026-10-10

### Fixed
* **Steam app icons were not found for newer games** (for example *Gears of War: E-Day*): the slot stayed empty. Steam now serves community / client icons from `shared.fastly.steamstatic.com` and `shared.akamai.steamstatic.com` under `/community_assets/images/apps/<appid>/<hash>`, while the old hosts (`cdn.cloudflare.steamstatic.com`, `cdn.akamai.steamstatic.com`, `media.steampowered.com`, `steamcdn-a.akamaihd.net`) return 404 for such games. The new hosts are tried first, the old ones stay as a fallback for older games.
* **SteamGridDB requests could hang until the timeout** although the site answered instantly in a browser. Requests (including the API key check) now go through the system `curl.exe` and fall back to the built-in .NET client only if it is missing. The .NET connection limit per host (2 by default) is raised to 32, `Expect: 100-continue` is turned off and idle connections are dropped after 15 s. After an aborted request or a network error the SteamGridDB connections are closed, so one stuck request no longer blocks all the following ones (cards, key check). Stopping a background request no longer waits for the blocking network call to return.
* **The Settings window opened only after the API keys had been checked** (up to 25 s for SteamGridDB and as long again for the Steam Web API when a service did not answer). The window now opens at once; the badge next to a key appears as soon as its check finishes. Changing the key text cancels the check of the old text, and *Cancel* restores the real state of the checks instead of "not checked yet".
* **The logo could stick out of the background preview** at 100 % size. The logo together with its margins is now kept inside the background.
* **A card showed the shared default logo position instead of the game's own saved one** when the "default for all games" checkbox was on, and saving then overwrote the game's own value. The saved position of a game / ROM is now shown first; the default is used only when the game has none yet.
* **ROMs launched from an archive (through `SCLauncher.exe`) showed the launcher's icon instead of the emulator's** in Library, on hover and in the list. The emulator is now taken from the `--emu` launch argument, such shortcuts are recognised as ROMs, the card opens the archive as the ROM and "open location" points to the file itself.

### Improved
* **Cards of games that are already in the library open without the network.** The name comes from the shortcut, covers from `config\grid`, App ID and the list of cover regions from `cover_sources\<id>.json`; for licensed games the official images are taken from the local Steam client cache (`appcache\librarycache`: capsule, header, hero, logo, icon). Nothing is downloaded until you change something: the Steam launch-exe hint is skipped, and the full list of regions is loaded when you click the region button. If a saved Steam icon is missing or completely black (a broken old `.ico` → `.png`), it is replaced with the icon from the local Steam cache.
* **App ID, its source (Steam / SteamGridDB) and the list of regions are now saved** in `cover_sources\<id>.json` when a game is added (including silent import) or a card is saved. The values already written are kept if a new save does not provide them.
* For games added before this metadata existed, the card looks up the App ID in the local Steam apps database (*Settings → Steam Web API*), using the game folder name, then the shortcut name, then the card title. Only an exact match is used; if several games share the name, nothing is guessed and the App ID field stays empty. The region of such games is taken as English and the source badge as Steam.
* ROM archive listing is cached (path + size + date), so reopening a card no longer runs 7-Zip again; the 7-Zip location is cached too.
* Picking the main file in a ROM folder is faster for folders with many files (the check for a neighbouring `.cue` / `.m3u` / `.ccd` / `.mds` / `.toc` is done once per folder).
* The delay before the autocomplete search starts after typing in the name field is 300 ms instead of 150 ms, so it fires less often while you are still typing.

### Changed
* Application version is now 2.0.5.

---

## [2.0.4] - 2026-10-09

### Added
* **Platform-aware SteamGridDB covers for ROMs.** SteamGridDB cannot filter covers by platform, so a game used to get covers from every release (Game Boy, GBA, SNES, PS1, ...) mixed together. The ROM's platform is now detected from the file extension (including the file inside an archive), the emulator profile (known emulators such as Flycast, snes9x, Dolphin), the RetroArch core, the emulator's extensions, or the names of the nearest folders. Covers whose description names that platform go first, covers with no platform mentioned stay in the middle, and covers for another platform go last. It is a priority, not a filter, so nothing is hidden. Applies to silent ROM import, the ROM card (loading and the alternatives list of the vertical and horizontal covers) and follows a change of emulator or ROM in the card.
* **Archive extraction progress window.** If unpacking a ROM archive takes longer than about a second, a small window with a progress bar, percentage, unpacked / total size and a **Cancel** button is shown (zip: exact size; 7z / rar: percent reported by 7-Zip). Small archives unpack without the window flashing. `SCLauncher.exe` is regenerated automatically (helper version 34).
* **Full file names on hover.** In both panels, hovering over a name that does not fit into the *Name* column shows a tooltip with the full name (useful for ROMs like `Alone in the Dark - The New Nightmare (USA) (Disc 1).cue`).

### Fixed
* **A ROM archive was marked as "not sure" and opened in the card although there was only one correct file:**
  * `(v1.1)` after the region (`Dino Crisis (USA) (v1.1).7z`) was treated as a patch version. Revisions in No-Intro / Redump style are now recognised as the game itself.
  * A numeral that is part of the title (`Micro Machines V3 (USA)`) was treated as a version.
  * An archive that contains a single disc image (`.cue` + `.bin` parts) is now judged by the file inside, not by the archive name.
  * Nintendo Switch is not affected: `[vN]` in `.nsp` / `.xci` names is still an update and is never picked automatically.
* **Wrong game and no covers for titles with a trailing article** (`Mummy, The (USA)` found *Mummy on the run*). `Name, The` / `A` / `An` is now turned into `The Name` before searching SteamGridDB, in the card, batch add and the autocomplete list.
* **The logo "default for all games" checkbox stayed on for every next card**, and changing the logo in a card silently replaced the saved default. The checkbox is now unchecked as soon as the logo position or size differs from the default (dragging, slider, scale). A new default is saved only when the checkbox is ticked again. Saving a card where the checkbox was unchecked because of a deviation no longer turns the saved default off for other games; unchecking it by hand without changing anything still disables the default.
* **ROM shortcuts without an icon in Library / Import:** if the shortcut has no icon path, the icon is now looked up in `config\grid` (`<appid>_icon.*`) next to `shortcuts.vdf`.
* **Tiny icons from SteamGridDB (pixel art under 512 bytes) were rejected as a failed download.** The size threshold for icons is lowered; covers keep the old one.
* If the full-size cover could not be downloaded but its thumbnail from the picker window was loaded, the thumbnail is used instead of resetting the slot to the placeholder.
* The status line showed **"5 of 4"** after loading covers from SteamGridDB (there are five slots including the icon). Now "5 of 5" in all languages.

### Changed
* The ePSXe preset now has default launch arguments `-f -nogui -loadbin {rom}`.

---

## [2.0.3] - 2026-10-09

### Fixed
* **The window froze ("Not responding") after pressing *Add selected games to library*, before the first card appeared.** The "already in Steam" check re-parsed the whole `shortcuts.vdf` for every selected game, and Steam was closed with a call that did not let the window process messages. The file is now parsed once and cached (it is re-read only when it changes), and Steam is closed without blocking the window.
* **Silent ROM import: a sequel could get the title and covers of the first game** (for example *Dead to Rights II* was matched to *Dead to Rights*, so both shortcuts ended up with the same name and cover). Part numbers (`2`, `II`, `Part 2`) are now taken into account when ranking SteamGridDB results, and if the best match is a different part, the ROM is opened in the regular card instead of being added automatically.
* Two ROMs with the same title on the same emulator (for example *Disc 2* of a game) could get the same shortcut ID, so Steam merged them and the second one lost its covers. A free ID is now chosen automatically.
* Editing a ROM shortcut could change another shortcut that uses the same emulator and ROM folder. The shortcut is now re-read by its ID before saving.
* SteamGridDB temporary failures (429, 5xx, timeouts, dropped connections) are retried with a growing delay instead of immediately showing "covers failed to load". A network error while checking the API key at startup no longer greys out the SteamGridDB button until the app is restarted.
* Cancelling a batch or closing a card now stops reading a 7z / rar archive right away.

### Improved
* Refreshing the panels is faster: `shortcuts.vdf` is looked up only in the Steam profile folders instead of scanning the whole `userdata` folder (thousands of cover images), and the drive label and free space no longer go through WMI. This is noticeable after adding games and with *Refresh* / `F5`.
* A batch started from the main window refreshes the panels once at the end instead of after every card.

### Changed
* Silent ROM import adds a shortcut directly, without opening a hidden card, when everything is detected confidently; otherwise the ROM goes to the regular card queue.

---

## [2.0.2] - 2026-10-08

### Added
* **Background and logo composition in the game card** — the hero background and the logo are now one preview slot, like in Steam: the logo is drawn over the background. Drag the logo to move it (it snaps to the five positions Steam supports: top left, top center, center, bottom left, bottom center) and use the mouse wheel or the slider to resize it from 10 to 100 %. 
* **Logo position is saved to Steam** — position and size are written to the Steam config of every profile for new shortcuts, edited shortcuts and licensed games, and are read back when the card is opened again.
* **Default logo position and size** — new checkbox under the scale slider in the *Background & logo* slot. When it is on, the current logo position and size are saved as the default and applied to every card (new games, existing shortcuts and ROMs) and to auto-import / batch add, including games added without covers. Turning it off returns to per-game values. The setting is stored in `config.ini`.

### Fixed
* **Silent ROM auto-import** 

### Changed
* The game card layout: the vertical cover stays on the left, the horizontal cover moves under it, and the hero slot is widened and shows the background with the logo. The separate logo slot is hidden but still holds the logo image, source and alternatives.

---

## [2.0.1] - 2026-10-05

### Fixed
* The **Only with upscaler libraries** filter in Library / Import now also hides ROM shortcuts that have no libraries. Previously ROMs were always shown.
* Upscaler libraries (DLSS, DLSS RR, DLSS FG, FSR, XeSS, XeLL) located deep inside a game folder were not detected, for example Unreal Engine games with `Engine\Plugins\Runtime\Nvidia\DLSS\Binaries\ThirdParty\Win64`. The folder scan depth is increased from 6 to 12 levels in all scanners: tile version, `.sc_orig` backup search, game folder walk and the game card.

---

## [2.0.0] - 2026-10-04

Major feature release: launcher import, ROMs/emulation, upscaler management, built-in Steam database, and large-scale UI/architecture improvements.

### Added
* **Launcher import (Library / Import)** — detect and import installed games from Epic Games, GOG Galaxy, Ubisoft Connect, EA App, Battle.net and Xbox into Steam as non-Steam shortcuts. Dedicated tabs, filters (“From launchers”), auto-import option, launcher-specific badges, covers and launch handling (including silent client start / cleanup for Ubisoft and Battle.net).
* **ROMs mode** — browse folders and ROM files filtered by the active emulator’s extensions. Adding a ROM creates a Steam shortcut that launches it through the selected emulator.
* **Emulator profiles** — full manager in Settings (add / edit / remove). Custom launch-argument templates, ROM extensions, archive-extraction options and per-emulator icons.
* **RetroArch integration** — core picker (default core stored per emulator profile), detection of cores that can read archives natively, smart temporary extraction when needed.
* **ROM archive support** — zip / 7z / rar / tar / gz / bz2 / xz via 7-Zip (optional download). Temporary extraction + cleanup after the emulator exits. Generated **SCLauncher.exe** helper for archive and complex launcher wrappers.
* **Upscaler libraries** — download and version management of DLSS / FSR / XeSS / XeLL. Replace libraries inside selected games (originals kept as `.sc_orig`), restore later, and filter the library view to games that contain upscaler DLLs.
* **Built-in Steam apps database** — gzip+base64 snapshot of the Steam application list is embedded and extracted on first run. Title/AppID search works immediately without a Steam Web API key; users can still refresh the database with their own key.
* **Startup splash screen** — animated loading screen with progress while types are compiled, libraries loaded and configuration read.
* **Small-screen / high-DPI adaptation** — fixed-layout windows shrink to the working area and become scrollable when necessary; sizable windows are constrained to the screen. Correct behaviour under Windows display scaling (e.g. 150 %).
* **External / community language files** — localisation can be overridden or extended via editable files in the `lang` folder (format validation + fallback to built-in strings).
* **Library preheating** — background loading of Steam library and launcher data while the main window is idle, so the Library/Import browser opens faster.

### Improved
* Steam Library browser completely reworked: multi-source view (Steam + launchers), filters, upscaler actions, seamless transition from the main window, performance and visual polish.
* Batch-add flow (progress, cancellation, status text) and overall UI responsiveness during long network / file operations.
* Game card editor extended for ROM entries, launcher-style shortcuts and upscaler controls.
* Settings dialog reorganised to host Emulators (ROMs) and Upscaler libraries sections.
* Path handling, free-space checks and inter-panel move operations.
* Local Steam database search (in-memory index, tier/junk scoring).
* Overall stability, localisation coverage and consistency across all supported languages.

### Changed
* Main “Steam Library” button renamed to **Library / Import** to reflect the new multi-source capabilities.
* Application version bumped to 2.0.0 (major version for the new launcher-import, ROMs and upscaler feature set and the corresponding architectural growth).

---

## [1.2.2] - 2026-09-26
### Fixes
* Fixed detection of games already added to Steam
* The actual game path is now checked instead of relying only on the game name. The actual location on disk is checked.
* Steam CDN remains as a fallback when no local icon is available.
* The button now correctly shows the number of new games only.
* If only games already in Steam are selected, the Add button is hidden.

### Added
* Path fields in both panels are now fully editable. Press Enter after entering a path to navigate to it.
* Panel headers now show the volume name + drive letter instead of the generic folder name.

---

## [1.2.1] - 2026-09-26

### Added

* **Steam Library** — browse and edit games directly in the library.
* **Licensed games support** — covers and launch parameters can now be viewed and edited.
* Improved Steam profile and game data detection.
* Improved EXE and launch parameter detection.
* Added automatic backups before modifying Steam data.

### Fixed

* Various issues with Steam data, game detection, covers, and launch parameters.


---
## [1.1.1] - 2026-09-22
### Added
- Region setting for Steam cover language, independent of the interface language.
- Full grid of available cover languages in the game card, showing only languages that actually have covers for that game.
- Automatic game title translation when switching the cover language.
- Custom application icons are now saved and applied to shortcuts, with automatic SteamGridDB fallback when Steam has none.
### Improved
- Improved App ID matching for already-added games, based on folder and shortcut names.
- Improved custom icon downloading, format detection, and rendering reliability.
- Improved responsiveness during automatic batch game addition.
- Improved thumbnail selection windows with centered, evenly spaced layouts.
- Improved accuracy of cover language availability detection.
- Improved Settings dialog layout; removed a redundant profile status label.

---

## [1.1.0] - 2026-09-21

### Added
- Steam Web API support for more accurate game title and App ID searches.
- Local Steam game database with saved titles and App IDs for faster searches.
- EXE filter setting to optionally include game launchers in executable suggestions.

### Improved
- Improved application stability and responsiveness during network operations and cover loading.
- Improved search speed using the local game database and in-memory index.
- Improved SteamGridDB and cover loading behavior.
- Improved cancellation and skipping of ongoing operations.
- Improved title and launch parameter suggestions and focus handling.
- Improved overall UI consistency and localization.

---

## [1.0.1] - 2026-09-20

### Fixed
- Covers from a previously opened game card could be applied to a game without a Steam App ID.
- A game whose executable sits in a common subfolder (for example `bin`) was wrongly reported as already in the Steam library.

---

## [1.0.0] - 2026-09-20

First public release.

### Added
- Two-panel game library browser (panels **C** and **D**) with search, sorting, folder sizes and an "already in Steam library" marker.
- Adding non-Steam games to Steam: single game card or batch mode with optional auto-fill for confidently detected games.
- Game card editor: title, executable, start folder, launch parameters and four cover slots (vertical, horizontal, hero, logo).
- Cover sources: official Steam assets (with cover-region selection) and SteamGridDB (API key required).
- Executable detection, including a hint taken from Steam's own launch data.
- Moving games between the two panel folders with progress, speed and free-space checks; Steam shortcuts are updated to the new paths.
- Manual backup and restore of `shortcuts.vdf`.
- Interface languages: Русский, English, 简体中文, Español, Português (Brasil), Deutsch.
- Keyboard shortcuts for both panels (Enter, Space, Delete, Ctrl+A).
- Application icon, embedded into the window and the executable.
- Build script (`build/build.ps1`) and a GitHub Actions release workflow.
