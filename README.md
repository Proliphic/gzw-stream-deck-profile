# GZW Stream Deck Profile

![GZW Stream Deck Profile: four Stream Decks showing the main page, Medical, Stims and Emotes folders](images/banner-v4.png)

A Stream Deck profile for **Gray Zone Warfare**: one button per grenade, medical item, stim, light/laser and emote, with colour-coded icons and folders.

> Unofficial fan project by **Proliphic**. Not affiliated with or endorsed by MADFINGER Games.

![Profile layout: main page, Medical, Stims and Emotes folders](images/profile-layout-v4.png)

## Download

**[⬇ Download GZW-Stream-Deck-Profile-v1.0.4.zip](https://github.com/Proliphic/gzw-stream-deck-profile/releases/latest/download/GZW-Stream-Deck-Profile-v1.0.4.zip)** (v1.0.4), or see all versions on the [Releases](https://github.com/Proliphic/gzw-stream-deck-profile/releases) page and what changed in the [Changelog](CHANGELOG.md). It contains:

- `GZW - Proliphic.streamDeckProfile`: the profile
- `Default profile button/`: an icon for a button that opens the GZW profile
- `READ ME FIRST.txt`: setup steps
- `Keybind Guide.txt`: every button's key and the GZW action to bind it to
- `Stream Overlay/`: optional on-screen display of your button presses for OBS and Streamlabs

☕ **Free to download.** If it helped you out and you'd like to say thanks, you can [buy me a coffee on Ko-fi](https://ko-fi.com/proliphic). Tips help keep it updated and fund new tools.

**Requirements:** a 15-key Stream Deck and the Stream Deck app 7.6 or newer on Windows.

## Setup

1. **Import the profile.** Double-click `GZW - Proliphic.streamDeckProfile`, or use Stream Deck → gear icon → Profiles → Import.
2. **Add the GZW button to your Default profile.** Switch to your Default profile, drag a **Switch Profile** action onto a free key, set it to *GZW - Proliphic*, then **Set from File** with `Profile - GZW (Text).png`.

   <img src="images/gzw-button.png" width="72" alt="GZW profile button">

3. **Point the Back button at your Default profile.** In the GZW profile, select the grey **Back** key on the main page and choose your own Default profile.
4. **Auto-switch.** This works automatically if GZW is in Steam's default folder. If it's installed somewhere else, start GZW, then go to Stream Deck → gear icon → Profiles → *GZW - Proliphic* → **Application**, and pick Gray Zone Warfare.
5. **Set your in-game keybinds** using the tables below. In GZW, open Esc → gear icon → **Controls**, click an action's bind slot, then press the matching Stream Deck button.

## Keybinds

Each button taps one key. Bind that key to the matching action in GZW. Action names in the game may be worded slightly differently.

### Main page

| Button | Key | Bind to this in GZW |
| --- | --- | --- |
| Frag | G | Frag grenade |
| Flash | F6 | Flash / stun grenade |
| Smoke | F7 | Smoke grenade |
| Stop Bleeding | H | Hemostatic (stop bleeding) |
| Flashlight | T | Flashlight |
| IR Illuminator | F8 | IR illuminator |
| Laser | F9 | Laser |
| IR Laser | F10 | IR laser |

### Medical folder

| Button | Key | Bind to this in GZW |
| --- | --- | --- |
| Wounds | F1 | Bandage (treat wounds) |
| Surgery | F2 | Surgery kit (organs) |
| Splint | F4 | Splint (bones) |
| Blood | F5 | Blood bag |
| Pain Killers | F11 | Painkillers |

### Stims folder

Left to right in the same order as GZW's **Controls → STIMS** list, so you can bind them top to bottom:

| Button | Key | GZW action |
|---|---|---|
| HPR-3-S | Num 1 | Organs |
| ORI-12 | Num 2 | Bones |
| EPO | Num 3 | Blood |
| Strychnine | Num 4 | Stamina |
| Morphine | Num 5 | Pain |
| DT-0X | Num 6 | Toxicity |

> **Important:** GZW also uses **Num 4 to Num 0** by default as second binds for the Quick Action Menu categories (Healing, Tactical, Grenades, Provisions, Stims, Gadgets, Emotes). In **Controls → QUICK ACTION MENU**, change each of those Num binds from **Press** to **Hold**. A quick press from the Stream Deck then uses the stim, and holding the key still opens the category.

### Emotes folder

In the same order as GZW's **Controls → EMOTES** list:

| Button | Key |
|---|---|
| Hello | Y |
| Come Here | not set |
| Point | not set |
| Thumbs Up | not set |
| Thumbs Down | not set |
| Clap | Num . |
| Horns | Num 0 |
| Sit | Num 7 |
| Squat | Num 8 |

For the four without keys, give each its own unused key in the Stream Deck app (F3 or F12 are free), then bind the same key to that emote in GZW. Num 7, Num 8 and Num 0 also open Quick Action Menu categories, so keep those category binds on **Hold**.

## Stream overlay

For streamers and video makers: the download includes an optional overlay that lights up each button on screen as you press it, like the input displays in racing game videos.

![Stream overlay: idle on the left, Frag, Wounds and Laser pressed on the right](images/stream-overlay-preview.png)

- **OBS Studio:** uses the free [Input Overlay](https://github.com/univrsal/input-overlay/releases) plugin.
- **Streamlabs Desktop:** uses the free [NohBoard](https://github.com/ThoNohT/NohBoard/releases/latest) app with a Window Capture and a Color Key filter.

Setup for both is in `Stream Overlay/READ ME - Stream Overlay.txt`. The overlay reacts to key presses in Windows only and never touches the game. Folder buttons and emotes send no keys, so they aren't shown.

## Notes

- **Lights and lasers are one-tap buttons.** Each press toggles that device in the game. The icons don't change, so they can never show the wrong state.
- **G, H and T are normal game keys.** If they already do something else in your setup, re-record those buttons with free keys.
- **Folders return automatically.** Medical, Stims and Emotes jump back to the main page 1 second after you use them. To change the time or turn it off, select the folder's **Back** key in the Stream Deck app and adjust **Auto Exit**.
- **The buttons only press keys.** There are no macros or game-file changes.

## Support

Discord: **proliphic1**. Bug reports and suggestions are welcome in [Issues](../../issues).
