<h1 align="center">CS2 Clips</h1>

<p align="center">
  <b>Turn your CS2 demos into video clips of your kills, seen from both sides.</b><br>
  Free for Windows. Pick a match, pick moments, and the clips come out ready to share.
</p>

<p align="center">
  <a href="https://github.com/CS2Clips/cs2clips/releases/latest/download/CS2Clips.exe"><b>⬇ Download CS2Clips.exe</b></a>
  &nbsp;·&nbsp; <a href="https://github.com/CS2Clips/cs2clips/releases">All releases</a>
  &nbsp;·&nbsp; <a href="https://github.com/CS2Clips/cs2clips/issues/new/choose">Report a bug or ask for a feature</a>
</p>

![Your matches in CS2 Clips](docs/home.png)

## What it does

CS2 Clips reads a demo, finds every kill, multi-kill, clutch and grenade, and records the moments you
pick through CS2 itself, so the clips look exactly like the game:

- **Your view**: the moment from the eyes of the player who made it.
- **Victim view**: the same moment from the other side.
- **Map cam**: a fixed "security camera" spot that sees the action, picked from the lines of sight
  in your demos of that map and kept clear of smokes. An optional CCTV look is included.
- **Close moments become one take**: kills in the same round a few seconds apart are recorded in
  one go. Your view keeps running, while the victim view and the map cam cut to the next victim.
- **Layouts**: one view after the other, side by side, or **vertical 9:16** for TikTok, Shorts and
  Reels (two views stacked). Optionally everything is also joined into one video.
- **HUD**: keep the full game HUD, only the kill feed, or none at all.

Highlights are found for you: **won clutches** (1v1 up to 1v5) run from the moment the player was
left alone to the round won, and **4K and ACE** rounds are one clip each. Your match cards show them
at a glance, and the **★ Highlights** button picks the best moments of a match in one click: won
clutches, 3K and up, and wallbang, no-scope, blind and mid-air kills.

Filter by kills, multi-kills, clutches, headshots, smokes, flashes, HEs and molotovs, or only
grenades that hit an enemy. Choose whose clips to make from the scoreboard: yours, a teammate's or
an enemy's.

## Requirements

- Windows 10 or 11 (64-bit), with Microsoft Edge WebView2. It is part of Windows 11 and of most
  Windows 10 PCs; if it is missing, the app offers Microsoft's download page.
- CS2 installed through Steam
- A demo: in CS2 go to **Watch → Your Matches** and download a match. Compressed downloads work
  too: FACEIT (`.dem.zst`) and Valve replay links (`.dem.bz2`, `.dem.gz`). Put them in your
  Downloads folder or open them with **Open demo…**

## How to use

1. **Download** `CS2Clips.exe` and run it. There is nothing to install.
   - Windows may say *"Windows protected your PC"* because the app is new and not signed.
     Click **More info → Run anyway**.
   - The first start downloads the recording tools, [HLAE](https://www.advancedfx.org/) and
     [FFmpeg](https://www.gyan.dev/ffmpeg/builds/) (about 50 MB), from their official GitHub releases.
2. **Pick a match.** Your recent demos show up by themselves, with the score and your stats.
   Search, filter by map or result, and sort them. Right-click a match to open it with its
   highlights picked, show the demo in its folder, or move it to the Recycle Bin.
3. **Pick moments.** Choose whose clips, what kind of moments, and click rows to pick some
   (Ctrl/Shift for several), or let **★ Highlights** pick them. With none picked, all shown moments
   are recorded.
4. **Pick views and layout**, then click **Create clips**.
   - Close CS2 first. CS2 Clips starts it through HLAE and records each view while the demo plays,
     with CS2 tucked away at the edge of the screen. You can keep using your PC.
   - Recording happens in real time: a 10-second moment takes about 10 seconds per view, plus
     loading.
5. **Done.** The clips open in the app's own player. They are saved in **Videos\CS2 Clips**, in a
   folder named after the demo. **My clips** in the sidebar shows all of them at any time.
   - The video with every moment joined has **chapters**: its seek bar is split into one part per
     moment, as on YouTube. Hover to see the round and kill, or click a chapter under the player.
     VLC and MPC-HC show the chapters too.
   - Keys: Space play/pause, ←/→ 5 s, J/L 10 s, ↑/↓ previous/next, F full screen, M mute.

## Good to know

- **VAC and `-insecure`**: HLAE starts CS2 with the `-insecure` launch option. In that mode CS2
  cannot join VAC-secured servers, which keeps recording tools and your account apart. Let the
  recording finish and CS2 close by itself, then start CS2 normally to play.
- **Languages**: English, Português and Русский. The app starts in your Windows language; the
  button at the bottom left switches it.
- **Privacy**: everything happens on your PC. The app only goes online to download HLAE and
  FFmpeg once, to check for new versions on this page, and to read where the Donate button
  leads ([links.json](links.json)). It sends nothing about you or your matches.
- **Old demos**: CS2 only plays demos from recent game versions. After some CS2 updates, older
  demos stop playing in CS2, and so in CS2 Clips: their match cards say **TOO OLD FOR CS2**.
  Record your favourite matches while they are fresh.
- **Updates**: when a new version is out, an **Update** button shows up in the app's sidebar.
- **Files**: settings, caches and the log live in `%LOCALAPPDATA%\CS2Clips`.
  To uninstall, delete `CS2Clips.exe` and that folder.

## Troubleshooting

| Problem | Try this |
| --- | --- |
| No matches on the home screen | Download a match in CS2 (**Watch → Your Matches**), or use **Open demo…** |
| CS2 is not found | CS2 Clips finds CS2 through Steam. If it can't, it asks you to show it `cs2.exe`, in `...\steamapps\common\Counter-Strike Global Offensive\game\bin\win64` |
| Recording does not start | Close CS2 completely and try again. Check that HLAE is not blocked by your antivirus |
| "CS2 could not play this demo" | The demo is from an older CS2 version. After some updates CS2 no longer plays older demos; recent matches work |
| "CS2 stopped recording" | Try again. If it keeps happening, check that the demo plays in CS2 itself and report it with the log |
| "CS2 closed before the recording was finished" | CS2 crashed or was closed. Try again, maybe with fewer moments at a time |
| A clip has no map cam | No camera spot on record sees that area yet. More demos of that map give more spots |
| Your antivirus blocks `CS2Clips.exe` | New, unsigned apps are sometimes flagged by mistake. Check that the file's SHA-256 matches the one on the release page, then allow it |
| Anything else | Open an [issue](https://github.com/CS2Clips/cs2clips/issues/new/choose) and attach `%LOCALAPPDATA%\CS2Clips\work\log.txt`. In the app, **Help → Report a problem** opens both |

## Support CS2 Clips

CS2 Clips is free and has no ads. It is made by one person in their spare time, and every CS2
update can mean work to keep it recording. The **♥ Donate** button in the app's sidebar leads
here.

- **[♥ Donate by card or PayPal on itch.io](https://cs2clips.itch.io/cs2clips/purchase)**: from anywhere
  in the world, any amount you like.
- **[♥ Doe com Pix pela LivePix](https://livepix.gg/cs2clips)**: para quem tem conta no Brasil, qualquer
  valor a partir de R$ 1.

Other ways to help: ⭐ star this page, share your clips and the app with friends, and
[report problems](https://github.com/CS2Clips/cs2clips/issues/new/choose) when something goes wrong.

## Feedback

Bugs and ideas are welcome in [Issues](https://github.com/CS2Clips/cs2clips/issues/new/choose).
Please search first in case someone already asked.

## License

CS2 Clips is free to use but not open source: see [LICENSE](LICENSE). It is built on open source
software listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

CS2 Clips is not affiliated with or endorsed by Valve Corporation. Counter-Strike and CS2 are
trademarks of Valve Corporation.
