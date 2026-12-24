# The Ultimate Roblox ARG & Secret Hunting Field Manual (v4)

A comprehensive, end-to-end reference guide for uncovering hidden layers, subplaces, client-side secrets, file forensics, and cryptographic puzzles inside Roblox experiences.

---

## Phase 1: In-Game Client & Engine Tricks
Before touching external tools, extract every piece of information available inside the standard Roblox client.

* **The Report Menu X-Ray:** Press `Esc` -> **Report** -> **Specific Item**, then sweep your cursor across walls, floors, and props. The blue selection box highlights individual parts, instantly exposing false walls, hidden doors, and hollow blocks disguised as solid geometry.
* **Developer Console (`F9` / `/console`):** Open the **Client** tab to read `print()` and `warn()` outputs. Developers frequently leave debug logs, error file paths, or intentional lore dumps here.
* **Console Memory & Asset Inspection (`F9` -> Memory):** Expand **PlaceMemory** and inspect **Sounds**, **Textures**, and **MeshParts** currently loaded into RAM. Look for suspicious file names (e.g., `clue_2`, `MorseCode`, or Base64 strings).
* **MicroProfiler (`Ctrl + F6`):** Open the profiler to inspect real-time frame rendering and script execution spikes. If an empty room causes a script spike, an invisible loop or hidden trigger is active nearby.
* **Performance Stats (`Ctrl + Shift + F7`):** Watch **Network Receive** and **Physics** metrics as you walk around. Sudden spikes often indicate hidden parts loading in or invisible remote events firing.
* **Freecam Check (`Shift + P`):** Always test `Shift + P` in mysterious games—solo ARG creators sometimes forget to disable developer Freecam or leave it enabled for testers, allowing you to fly freely through the map.
* **Camera Clipping & Shift-Lock:** Enable Shift-Lock, zoom in closely, and angle your camera into corners, ceiling seams, and thin doors to see inside sealed rooms without triggering touch-bricks.
* **Physics, Emote & FPS Clipping:**
  * Align your character parallel to thin walls (`0.5`–`1` stud thick) and flick your camera in first-person (`Shift-Lock` + quick turn) to clip through unanchored or thin geometry.
  * Test R15/R6 emotes (`/e laugh`, `/e dance2`) against doors to shift your torso and camera pivot past thin barriers.
  * Adjusting FPS caps (`30`, `60`, `240`) alters physics collision step calculations, occasionally letting you slip through wedge seams that are solid at default frame rates.
* **Spatial Audio & Voice Chat Clues:** Walk slowly near empty walls, radios, or NPCs with spatial audio/camera audio enabled—directional panning from invisible `AudioEmitter` or `Sound` objects often pinpoints hidden triggers.
* **Chat & Command Probing:** Type lore keywords into the standard chat bar or test `/e` emotes to trigger hidden `Player.Chatted` listeners.
* **Lighting & Graphics Manipulation:** Set Graphics Quality to **1** (Manual) to disable heavy fog, shadows, and post-processing effects (`Blur`, `ColorCorrection`), instantly making dark mazes and obscured text legible.
* **Private Server & Real-World Time Triggers:**
  * Test joining a free **Private Server**—some ARGs spawn alternate rooms or events when `game.PrivateServerId ~= ""`.
  * Check games at specific real-world hours (e.g., midnight or 3:00 AM UTC) or adjust your PC's local clock/time zone, as scripts reading `os.date()` or `DateTime.now()` frequently guard time-gated doors.

---

## Phase 2: Browser Extensions, Subplaces & API Snooping
Most Roblox ARGs span across multiple experiences, alt accounts, and unlisted assets. Power-user browser extensions expose hidden API data directly on the Roblox website without manually querying JSON endpoints.

### Essential ARG-Hunting Browser Extensions
* **RoValra (Top All-in-One Open-Source Choice):** Free, open-source extension that unlocks critical investigation tools directly in your browser:
  * **Built-In Subplace Viewer:** Lists subplaces directly on an experience's page without needing badges or external crawlers.
  * **Private, Hidden & Banned Entity Viewers:** Lets you view private games, games hidden from a user's or group's profile, and profiles of banned/terminated accounts involved in older ARG lore.
  * **Server Uptime & Region Tracking:** Shows exact server uptime (useful for spotting long-running persistent servers or time-based world events) and lets you filter servers by region.
  * **Outfit Viewer, Last Online & Hidden Products:** Displays saved user outfits, last-seen timestamps, and gamepasses/developer products even on private or moderated experiences.
* **BTRoblox (Better Roblox):** Essential for asset forensics—adds direct **Asset ID copy buttons**, shows exact asset/badge creation dates, previews 3D models/audio/decals directly on catalog pages, and lets you inspect the underlying hierarchy of public models.
* **RoSeal *(Legacy / Archived)*:** Historically a powerhouse for viewing hidden unreleased/moderated avatar items, exact badge obtainment timestamps on hover, server place version numbers, and experience ban status. *(Note: Officially discontinued and unlisted in December 2026; if you still have it installed or use its archived GitHub build, its server place-version and badge-hover timestamp tools remain great for ARG tracking, though RoValra now actively maintains most of its investigative features).*
* **RoPro:** Helpful for quick profile/item metadata lookups and sandbox avatar previews when inspecting suspicious UGC items.

### Website & API Techniques
* **Subplace Discovery via Badges & Crawlers:** If an extension misses a subplace, check the **Badges** tab on the game's main page, query `develop.roblox.com/v1/universes/[UNIVERSE_ID]/places`, or run a dedicated subplace scanner (such as Subplacity) to list every place tied to a `UniverseId`.
* **Deeplink Joining (`roblox://`):** If you uncover a hidden `PlaceId`, try forcing the client to launch directly into it via your browser address bar:
  `roblox://experiences/start?placeId=YOUR_PLACE_ID` *(Works unless the developer restricted entry via `TeleportData` or `ReservedServer` checks).*
* **Sequential Asset ID Stepping:** Every image, decal, audio, and model has an incremental **Asset ID** in its URL. Add or subtract `1` through `15` from a known clue's Asset ID in your browser to uncover unlisted test uploads or cut clues uploaded right before or after it.
* **Direct Asset Delivery Fetching:** Paste `https://assetdelivery.roblox.com/v1/asset/?id=[ASSET_ID]` into your browser to force a download of raw `.rbxm` models, `.png` textures, or `.ogg` audio files, bypassing standard catalog page blocks.
* **Avatar, Outfit & Inventory Inspection:** Inspect the developer's **Inventory** (Decals, Audio, Models, Badges, Plugins), **Favorites**, and **currently worn/saved outfits**—creators often hide text on custom classic T-shirts or UGC accessories.
* **Group Affiliates & Ranks:** Check the linked Roblox Group's **Affiliates** (Allies and Enemies) and **Member Ranks**—alt accounts, hidden groups, and encoded rank names are common ARG hiding spots.
* **Historical Archives & Timestamps:**
  * Run game URLs, creator profiles, and group links through the **Wayback Machine** and **RoMonitor Stats** to recover deleted descriptions, old thumbnails, and past badge names.
  * Compare `UserId` creation ranges and exact `ISO 8601` badge/asset upload timestamps against external YouTube or Pastebin posts to verify canon accounts and expose fake copycat "gamejackers."
* **Uncopylocked Studio Inspection:** Always click the `...` button on a game page. If **Edit in Studio** appears, the place is uncopylocked—open it in **Roblox Studio** to read every script, search `ServerStorage` and `ReplicatedStorage`, and select all parts with `Transparency = 1`.

---

## Phase 3: Client Modification & FastFlags (Safe Tweaking)
Some meta-ARGs require modifying local client settings to reveal hidden engine layers. Always stick to safe configuration overrides rather than exploit software (which triggers Hyperion/Byfron bans).

* **Custom Bootstrappers (Bloxstrap / Fishstrap):** Use open-source bootstrappers to safely inject `ClientSettings\ClientAppSettings.json` (FastFlags), swap local client files, view server IP/regions, and prevent Wednesday Roblox updates from overwriting your setup.
* **Niche FastFlag Debugging Tricks:**
  * **Rendering & Wireframe Overrides:** Flags that force wireframe rendering, strip textures, or override lighting engines (e.g., switching Compatibility vs. Future lighting) expose hidden meshes or text floating inside solid blocks.
  * **Collision & Physics Visualizers:** Debug flags that highlight contact points, awake parts, or decomposition geometry distinguish fake walls (`CanCollide = false`) from solid walls.
  * **UI & Text Bounds Outlines:** Debug flags that draw bounding boxes around `BillboardGui` and `SurfaceGui` elements instantly reveal invisible text labels (`TextTransparency = 1`) floating in mid-air or plastered onto blank walls.
  * **Network Log Verbosity (`FLogNetwork`):** Setting `FLogNetwork` to a higher integer (e.g., `7`) in `ClientAppSettings.json` forces the `F9` console and local log files to print detailed network replication events, remote calls, and asset download URLs in real time.
* **Local Asset Replacement (`content` folder):** Replacing default skyboxes, terrain textures, cursor icons, or fonts (`SourceSansPro`) in `%localappdata%\Roblox\Versions\<version-hash>\content` can align custom ARG overlays or render obscure Unicode/symbol ciphers that otherwise appear as blank boxes (`□`).

---

## Phase 4: Local Cache, Logs, Memory & File Forensics
When clues are buried inside downloaded game files, logs, or RAM, extract and inspect the raw data.

* **Automated Real-Time Cache Dumping (`BloxDump`):** Run **BloxDump** (clearing old cache on startup) before joining an ARG experience. It monitors Roblox's local CDN cache non-invasively and automatically decodes proprietary formats in real time:
  * Converts compressed 3D Khronos/BCn textures (`.ktx`) and 2D textures straight into `.png` files.
  * Decompresses Draco and binary Roblox meshes (`v1`–`v7`) directly into `.obj` files ready for Blender.
  * Extracts `.ogg` audio, `.webm` video, `.ttf` fonts, `.rbxm` files, and `.json` **localization/translation tables** (which frequently contain unused or secret dialogue strings).
* **Manual HTTP Cache Inspection (`%localappdata%\Temp\Roblox\http`):** If inspecting files manually, sort the cache folder by **Date Modified**, copy the newest files, inspect their magic bytes in **HxD**, append the proper extension, and open them.
* **Post-Session Log Mining (`%localappdata%\Roblox\logs`):** Open your latest `.log` file in VS Code or Notepad++ and search (`Ctrl + F`) for `http`, `rbxassetid://`, `Teleport`, `Error`, or `Warning`. Even if a secret subplace kicks you in `0.1` seconds, the exact kick message (`Player:Kick("...")`) and target `PlaceId` are saved here permanently.
* **Memory Dumps (`RobloxPlayerBeta.exe`):** While in-game, open Windows **Task Manager**, right-click `RobloxPlayerBeta.exe`, and click **Create dump file**. Run **Sysinternals Strings** on the `.dmp` file to dump plain-text chat histories, remote event names, sound URLs, and loaded string variables into a searchable text file.
* **Deep Roblox File Format Forensics:**
  * **`.rbxm` / `.rbxmx` Models:** Convert binary models to XML (`.rbxmx`) or inspect them with `rbx-dom` / Lune to read `StringValue` objects, `Attributes`, `Configuration` folders, and embedded script sources.
  * **`.mesh` / `.obj` Files:** Inspect dumped 3D meshes in Blender or a hex editor to catch **text spelled out in 3D vertices** hidden inside solid cubes or far below the map floor.
  * **`.ogg` Audio Metadata:** Check Vorbis comments (`METADATA_BLOCK_VORBIS_COMMENT`) and custom `LoopRegion` tags using **ExifTool** or **HxD** for hidden text strings.
  * **PNG Chunks & Appended Archives:** Inspect PNGs for custom `tEXt`/`zTXt`/`iTXt` chunks, or right-click suspicious images/models with **7-Zip -> Open Archive** to check for `.zip`/`.rar` files concatenated past the end-of-file (`IEND`) marker.
* **Audio & Video Forensics:**
  * Open audio in **Audacity** or **Sonic Visualiser** to inspect high-resolution **spectrograms** for drawn images/QR codes, reverse backmasked speech (`Effect -> Reverse`), and adjust tempo/pitch.
  * Use **VLC** (`E` key for frame-by-frame stepping) or **FFmpeg** (`ffmpeg -i video.mp4 frame_%04d.png`) to catch single-frame subliminal flashes in ARG videos.
* **Image Steganography:** Run decals and screenshots through **Aperi'Solve**, **StegOnline**, or **Photopea/GIMP** to isolate RGB color channels, analyze LSB bit-planes, and push Exposure/Levels/Curves to reveal text hidden in near-black (`#010101`) or near-white (`#FEFEFE`) pixels.

---

## Phase 5: Ciphers, URLs & Pattern Recognition
Use **CyberChef** (especially its *Magic* auto-detector) and **dCode.fr** to crack text clues rapidly.

### Quick Cipher Identification Table
| Pattern / Clues | Likely Format | How to Decode |
| :--- | :--- | :--- |
| Only **`0` and `1`** | Binary | Group into 8-bit bytes and convert to ASCII. |
| **Dots and dashes** (`. -`) or blinking lights | Morse Code | Short flashes = `.`, long flashes = `-`. |
| Numbers **`1`–`26`** | A1Z26 | Convert numbers to alphabet positions (`1=A`, `26=Z`). |
| Characters **`0`–`9` and `A`–`F`** | Hexadecimal | Convert Hex to ASCII text. |
| Mixed letters/numbers ending in **`=`** or **`==`** | Base64 | Decode via CyberChef's *From Base64* operation. |
| Base64-like string **without `=`** (excludes `0`, `O`, `I`, `l`) | Base58 | Decode via *From Base58*. |
| Scrambled letters with **normal spacing/punctuation** | Caesar / Substitution | Run a Caesar brute-force (ROT1–25) or frequency solver. |
| Scrambled letters + a **keyword** found elsewhere | Vigenère Cipher | Use the keyword to decrypt in dCode or CyberChef. |
| **9-square grid** symbols (`┘`, `└`, `□`, dots) | Pigpen Cipher | Map the grid shapes and dots to letters. |
| Weird Unicode symbols (Wingdings, Zalgo, Braille) | Symbol Substitution | Paste into dCode's cipher identifier to match character sets. |

### Spot External URL Suffixes
Strings of random alphanumeric characters without spaces are almost always platform IDs:
* **7 characters:** Imgur image/album (`imgur.com/xxxxxxx`)
* **8 characters:** Pastebin paste (`pastebin.com/xxxxxxxx`)
* **10 characters:** Discord invite (`discord.gg/xxxxxxxxxx`)
* **11 characters:** YouTube video ID (`youtube.com/watch?v=xxxxxxxxxxx`)
* **6 to 11 digits:** Roblox Asset, User, Group, or Place ID

---

## Phase 6: Master Toolkit Checklist & Hunting Hygiene
* **Essential Software & Web Bookmarks:**
  * *Browser Extensions:* **RoValra**, BTRoblox, RoPro, RoSeal *(legacy/archived)*.
  * *Client, Cache & Network:* Bloxstrap/Fishstrap, **BloxDump**, Subplacity, Fiddler Classic / Wireshark.
  * *File, 3D & Binary:* HxD, 7-Zip, Sysinternals Strings, ExifTool, Blender, Notepad++ / VS Code.
  * *Media & Crypto:* Audacity, Sonic Visualiser, VLC, FFmpeg, Photopea/GIMP, Aperi'Solve, CyberChef, dCode.fr, Wayback Machine.
  * *Organization:* Obsidian, Notion, or Miro (for visual conspiracy-board mapping).
* **Document Everything:** Log every discovery with screenshots, exact subplace IDs, timestamps, and raw transcriptions so multi-step puzzles never hit a dead end.
* **Stay Within Roblox ToS:** Never use third-party Luau script executors, DLL injectors, or credential brute-forcers. Every legitimate Roblox ARG is solvable using standard gameplay, safe client configurations, non-invasive cache tools, public APIs, and external forensic tools. (this is complete bs, use whatever you want as long as it doesn't involve you looking up the answer!)
