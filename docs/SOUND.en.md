[← MineBeats](../README.en.md)　·　[Русская версия](SOUND.ru.md)　·　[Installation](INSTALL.en.md)

# Set up your sound system

Start with the demo and two PartyBoxes. Place them four blocks apart, facing your listening position. Stand halfway between them, step back three blocks and select **N → Deck → Demo → Go live**. If you have a portable LBJ in your inventory, turn it off in **N** to hear just the pair.

![Two PartyBoxes on separate stands in a dark studio](../assets/stereo.png)

## Stereo pair

Press **N** and identify the speakers by their coordinates. **Auto** assigns channels based on position and orientation. To route the channels yourself, click the channel button on the right until one speaker reads **Left** and the other **Right**. Select **Both** to play both channels through one speaker.

Turn around in place. The stereo image should stay between the speakers. Replace a stone side wall with wool and listen to the same passage again. Headphones make it easier to hear height and reflections behind you. If HRTF is unavailable, the mod switches to stereo rendering automatically.

## Subwoofer

Place a third PartyBox near the pair. Stand beside it, open **N → ⚙** next to its coordinates and switch **Full range** to **Subwoofer**. Select **Apply**. Start with the crossover at 100 Hz and bass at 0 dB.

![Subwoofer controls with the crossover at 100 Hz](../assets/sub-en.png)

| Setting | Range | Listening tip |
|---|---|---|
| Volume | 0–150% | Match the pair first. A speaker at 0% frees up its broadcast slot |
| Bass | −6 to +6 dB | If the bass sounds boomy near a wall, try cutting 2 dB |
| Delay | 0–100 ms | Pause before comparing settings. Changes take effect on the next start or after at least a third of a second of silence |
| Crossover | 50–160 Hz | Lower the frequency to keep more midrange out of the subwoofer |

Keep at least one full-range speaker for vocals and treble. All speakers in a broadcast share a timeline so the track keeps its tempo as you move between them.

## Two zones with different music

1. Keep the dance floor speakers assigned to yourself. Walk up to the PartyBox at the bar, open **N → ⚙**, use **Zone** to select a second DJ and choose **Apply**.
2. The second DJ must be in the same dimension and within 64 blocks of the speaker. They open **N** and tick **Accept**. Unchecking the box revokes consent.
3. Each DJ starts a separate broadcast. As you walk between zones, the mix favors the group you can hear most clearly. The owner can take the speaker back with **Me → Apply**.

Each DJ has one broadcast and up to eight speakers including their portable LBJ. The mod does not keep chunks loaded. If the last speaker is disabled, the broadcast ends after a short grace period.

## Listener settings

**N → Deck → Acoustics → EQ** opens seven bands from 63 Hz to 12.5 kHz. Changes affect only your playback. Save up to 32 curves in **My EQ profiles**, including the bass lift setting. To compare room effects, try **Clean sound** without reflections or reverb, then **Realism**.

Under **World & link**, turn off **Effects** to disable lighting and particles. Camera motion is off by default. **Diagnostics** shows sound paths, reflections and the share of each 10 ms interval spent processing audio. Leaving the world resets this mode.
