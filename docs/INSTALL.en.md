[← MineBeats](../README.en.md)　·　[Русская версия](INSTALL.ru.md)　·　[Audio setup](SOUND.en.md)

# Install MineBeats 1.0.0

**Minecraft loads MineBeats from a JAR in the `mods` folder.** The ZIP contains that same JAR and a guide. You never need to double-click the JAR or launch an EXE yourself.

Tested with **Minecraft Java 1.21.1**, **[NeoForge](https://neoforged.net/) 21.1.267** and **Java 21** on **Windows x64**. This build requires NeoForge for Java Edition. It does not run on Bedrock, Fabric or a vanilla profile.

## 1. Choose one download

Open [**Releases**](https://github.com/NavachroN22/MineBeats/releases/latest), select **v1.0.0** and expand **Assets**. The automatic **Source code** archives contain the repository materials. For the game, choose one of these files.

| File | Installation |
|---|---|
| `minebeats-1.0.0.jar` | Copy into the game profile’s `mods` folder |
| `MineBeats-1.0.0-Windows-x64.zip` | Extract into the profile root, the folder that contains `mods` |

Close Minecraft. If updating, first back up your world and previous JAR. In your launcher, open the folder for **the profile you actually run**. Create `mods` if it does not exist. Keep exactly one copy of MineBeats at this path.

```text
mods/minebeats-1.0.0.jar
```

Start NeoForge and look for **MineBeats** in the Mods list. Single-player uses the host’s installation. For multiplayer, install the same JAR on the dedicated NeoForge server and on every participant’s client, then restart the server. The server does not need Windows playback components.

## 2. Get your speakers

In Creative mode, search for LBJ under **Functional Blocks**. In Survival, follow the crafting grid below from left to right.

| Row | Portable LBJ | LBJ PartyBox |
|---|---|---|
| Top | Empty · String · Empty | Iron ingot × 3 |
| Middle | Iron ingot · Redstone dust · Iron ingot | Redstone dust · Note block · Redstone dust |
| Bottom | Empty · Redstone dust · Empty | Iron ingot × 3 |

With permission to run commands, you can give yourself a portable speaker and a stereo pair.

```mcfunction
/give @s minebeats:portable
/give @s minebeats:partybox 2
```

## 3. Play the demo

1. Place a PartyBox three blocks in front of you or put the LBJ in a regular inventory slot. Speakers inside backpacks or dropped on the ground do not count.
2. Press **N → Deck**. You can also right-click your PartyBox with an empty hand or right-click while holding the LBJ.
3. Select **Demo**, then **Go live**. The built-in beat works without an account. The screenshot shows two speakers already playing, so the button reads **Stop broadcast**.

![MineBeats deck broadcasting the demo through two PartyBoxes](../assets/deck-en.png)

Press **N** for Devices. You can rebind the key in Minecraft’s controls. **N → Players** lets you mute a DJ just for yourself. See [Audio setup](SOUND.en.md) to build a stereo pair.

<a name="privacy" id="privacy"></a>

## 4. Choose a source and listening mode

- **Files** uses Media Foundation on Windows x64. MP3, FLAC, WAV and M4A support depends on installed codecs. Choose **Files → + File**, then go live.
- **Yandex Music and VK Music** use [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Install it only if missing. Sign in on the service’s website. Hold **Shift** while selecting a web player for private listening. Opening it normally from the deck with a speaker available can start a broadcast automatically as music begins. The native web toolbar currently uses Russian labels.
- **Spotify** controls the Windows app. Each person listens in their own app. You need Premium to host a [Spotify Jam](https://support.spotify.com/us/article/jam/) or join one remotely. Check the invitation address before opening it.

The JAR contains two Windows executables. When you select a relevant source, the mod checks the embedded SHA-256, extracts the helper to a temporary folder and launches it. `MineBeatsFile.exe` reads local recordings. `MineBeatsWeb.exe` handles the web player and Spotify controls.

**Guest controls.** The DJ can turn off **Allow guest controls** in **N**. When enabled during a Yandex Music broadcast, a nearby player can right-click an active PartyBox with an empty hand to pause playback, skip tracks or search. Searches run in the DJ’s player and may appear in their service history.

**What gets shared.** During broadcasts the game server receives Opus audio, speaker positions, settings and playback timestamps. Guest searches send the query and track names. Creating a Jam invitation sends the invite link to the server. Web broadcasts can include ads. The mod does not record your microphone or system audio. Local file paths, passwords and cookies are not sent to the game server.

Broadcast only on trusted servers and only with the necessary rights and service permissions. [Section 2.7 of the Yandex Music terms](https://yandex.ru/legal/music_termsofuse/ru) limits use to personal, non-commercial purposes. Use private mode if you lack permission to rebroadcast.

<a name="verify" id="verify"></a>

## Verify your download

Download `SHA256SUMS.txt` from the same release. Open PowerShell in the download folder and run the command for your file. Compare all 64 characters with the corresponding entry. If they differ, do not run the file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\minebeats-1.0.0.jar
Get-FileHash -Algorithm SHA256 -LiteralPath .\MineBeats-1.0.0-Windows-x64.zip
```

## Troubleshooting

| Symptom | What to check |
|---|---|
| MineBeats is missing from Mods | Check the Minecraft and NeoForge versions, the active profile folder, nested `mods/mods` directories and duplicate JARs |
| Go live is unavailable | Make sure a speaker is enabled in your dimension. Check **N** and accept the connection if another player assigned you a speaker |
| The demo is silent | Check Master Volume, Jukebox/Note Blocks volume, the selected output device and personal mutes |
| Web player will not open | Check WebView2 Runtime, website access and any existing window for that player |
| Track progress is stuck | Try a different track or **Обновить** (Reload). Reloading stops the broadcast. Format, region and account restrictions can affect playback |

Client settings live in `config/minebeats-client.toml`. The library stores file paths in `config/minebeats-library.txt`. For help, include the version, source and error message. For web playback, share only the code from the `MineBeats playback status MEDIA` line in `logs/debug.log`. Keep the full log, library, login profile and cookies private.

Before removing the mod, back up your world and remove the placed speakers. Close Minecraft and delete the JAR. Stop a dedicated server before changing its files.
