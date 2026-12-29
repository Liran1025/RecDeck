# RecDeck

A small, free screen recorder for Windows. Press a shortcut, record your whole screen, get an MP4.

### [⬇ Download RecDeck.exe](https://github.com/Liran1025/RecDeck/releases/latest/download/RecDeck.exe)

Or click `RecDeck.exe` in the file list above, then the download button.

![The RecDeck window with a list of recordings](screenshots/main.png)

## What it does

- **Records the full screen** to MP4, with the computer's sound and the mouse pointer, and your microphone if you switch it on. Noise suppression can take clicks and breathing out of the microphone, at a level you choose for new clips and for each clip.
- **Replay.** Turn it on and RecDeck quietly keeps the last 30 seconds to 30 minutes. Something great just happened? Press **Save Replay** and you have it as a video. It can also run only while a game is open. If something stops it, it says so and comes back by itself.
- **Cut inside RecDeck.** A new clip opens on one large time line: the pictures, and right under them each sound in its own colour. Pull the two ends to cut. Each sound has its own two ends, its own mute and its own volume (a knob beside it, or the mouse wheel over its row), so you can cut or silence one without touching the other or the video. Saving makes a new video beside the original (or replaces it, if you choose), exact to the frame. Almost always the pictures are copied as they are, and only a few beside a cut are made again; with slow motion, zoom or text the whole video may be encoded again.
- **Watch.** A clip you already cut opens large, with one line of buttons. **Edit** brings the time line back.
- **Game, Discord and music apart.** In clips that have them, the game, Discord and Spotify each have a row and a volume of their own. Needs Windows 10 version 2004 or newer.
- **More editing** when you want it: slow motion, zoom, and text anywhere on the picture.
- **Saving in the background.** Press save and carry on, also while a game is open. If RecDeck or the computer goes down in the middle, the edit comes back the next time RecDeck opens.
- **Nothing gets lost easily.** When the drive is nearly full you are warned, and the recording is closed and kept before the room runs out. The same when Windows shuts down. You can close RecDeck while a clip is being saved: the saving goes on the next time. A power cut in the middle of a recording can still lose that recording.
- **Continue later.** Leave an edit in the middle, and it waits for you above the recordings.
- **Silenced means silenced.** A sound you silenced is left out of a new video, and out of what you copy or drag from RecDeck. If you replaced the original, the sound stays inside that file so you can bring it back.
- **Undo while editing.** `Ctrl` + `Z` takes back the last thing you did, `Ctrl` + `Y` brings it back.
- **Sounds.** Mark a piece of a clip and save only its sound. All the sounds you saved have a page of their own: play, search, rename, copy or delete them.
- **Copy a picture** from a clip straight to the clipboard, and step through it picture by picture.
- **Copy to share.** One click makes a light copy under 20 MB, ready to paste into Discord, WhatsApp or anywhere else. A line at the top shows how far it has come.
- **Sorted by game.** Each recording is saved in a folder named after the game or program you were in, and the recordings list has a button for each game, plus **Favorites** (a star on the card). Sort it by newest, oldest, longest, shortest, largest or smallest.
- **Instant Replay saving.** "Saved" opens in the top right corner the moment you press it, and you can press again right away: each press is a clip of its own. It starts about 30 seconds before the previous one ended, so nothing between them is lost. A thin green bar shows the file being written; if it is still being written when the message closes, a small ring around the Replay dot shows it instead.
- **Rename** a recording from the list (right-click or F2) or by clicking its name in the player.
- **Move to folder…** from the right-click menu: move a clip to another game's folder or to a new one. Its star comes along.
- **Delete** a recording from the list (right-click or the Delete key) or from the player. It goes to the Recycle Bin, and "Undo" brings it back.
- **Drag a clip out** of the list straight into Discord, WhatsApp or a folder.
- **A clip plays when the mouse rests on it** in the recordings list, without sound. A click opens the player as before. It can be turned off in Settings.
- **Select several clips** with the **Select** button (or Ctrl and Shift): copy, move, favourite or delete them all at once. A move or a delete can be undone in one click.
- **Settings** with a search: choose the folder, the microphone and the quality, and see about how big a minute of video will be. If something goes wrong, **Report a problem** there makes a text you can copy and send.
- **Stays out of your game.** While a game is full screen, RecDeck draws over it only the small Replay dot (you can turn it off), the short "saved" card when you save a Replay, the panel when you open it, and a short message when something is wrong, such as a full disk.
- **A small panel in the corner** to start a recording or save a Replay, also on top of a game. Choose its shape in Settings: bar, card or fan.
- **Keyboard shortcuts** that work everywhere in Windows, and that you can change.
- **60, 120 or 144 frames a second, plus 72 on a 144 Hz screen**, four quality levels. The rates that fit your screen are marked; each picture is taken in step with the screen's refreshes, so motion is smooth. The screen is taken on the graphics card, to keep up with the rate you chose; how many pictures really come depends on your computer and on how hard the game works it.
- English and Hebrew.

![Editing: one large time line with the pictures and each sound under them](screenshots/player.png)

![Watching a clip that was already cut](screenshots/watch.png)

<img src="screenshots/panel.png" alt="The quick panel as a bar" width="417">

## Download and install

1. Download **[RecDeck.exe](https://github.com/Liran1025/RecDeck/releases/latest/download/RecDeck.exe)**.
2. Open it. Windows may say *"Windows protected your PC"*, because RecDeck is not signed by a company. Click **More info**, then **Run anyway**.
3. Click **Install**. RecDeck now sits next to the clock and starts with Windows.

Needs Windows 10 or 11. Nothing else to install.

## Using it

| Shortcut | What it does |
|---|---|
| `Ctrl` + `Alt` + `R` | Opens the quick panel |
| `Ctrl` + `Alt` + `F` | Starts recording right away (press again to stop) |
| `Ctrl` + `Alt` + `O` | Opens RecDeck |
| `Ctrl` + `Alt` + `S` | Saves the Replay |

In the player: `Space` plays and pauses, `←` `→` jump five seconds, `F` is full screen, `M` mutes. While editing, `I` starts the clip where the line is and `O` ends it there.

All of them can be changed under **Keyboard shortcuts**. Recordings are saved in your Videos folder, or wherever you choose under **Settings**.

## Updates

RecDeck updates itself. When a newer version is published here it is downloaded quietly and installed in the background, in a few seconds and with nothing on the screen, also while you play. It waits only while you record, save or edit a clip, or use RecDeck's own window. RecDeck comes back the way it was, and what Replay was keeping carries on in the new version. **What's new** in Settings lists what each version brought. Automatic updates can be turned off in Settings; then RecDeck still looks for a new version and tells you once about each, and you choose **Update now** or **Later**. Each download is checked against the published file's fingerprint (SHA-256) before it is installed.

## Removing it

**Settings → Remove RecDeck**, or from Windows' list of installed apps. Your recordings stay.

## Privacy

RecDeck records only when you start a recording or turn Replay on, and the recordings stay on your computer unless you share them. RecDeck itself goes online only to GitHub: to look for a new version (also when automatic updates are off) and to download it. Like any site, GitHub sees your internet address then. Your recordings and settings are not sent.

## Terms of use

By installing RecDeck you accept these terms. They are also in RecDeck, under **Settings → System**.

- **Free, and as it is.** You may download RecDeck and use it for free. It is given as it is, without warranty. As far as the law allows, its maker is not responsible for damage or loss.
- **Keep a copy of what matters.** Any program or disk can fail. Keep a clip that matters to you in another place too.
- **You are responsible for what you record.** Ask before you record or share other people's voice or picture. Don't record a conversation you take no part in. Respect the rights in games, music and films.
- **Names.** Names of games and programs belong to their owners, who have no part in RecDeck.

<div dir="rtl">

### תנאי שימוש

בהתקנת RecDeck אתם מסכימים לתנאים האלה. הם נמצאים גם ב-RecDeck, תחת **הגדרות ← מערכת**.

- **בחינם, וכמו שהוא.** מותר להוריד את RecDeck ולהשתמש בו בחינם. הוא ניתן כמו שהוא, בלי אחריות. עד כמה שהחוק מאפשר, מי שיצר אותו לא אחראי לנזק או לאובדן.
- **שמרו עותק ממה שחשוב.** כל תוכנה וכל כונן יכולים להיכשל. קליפ שחשוב לכם, שמרו גם במקום נוסף.
- **מה שמקליטים באחריותכם.** שאלו לפני שאתם מקליטים או משתפים קול או תמונה של אחרים. אל תקליטו שיחה שאתם לא משתתפים בה. כבדו את הזכויות על משחקים, מוזיקה וסרטים.
- **מה עובר באינטרנט.** RecDeck עצמו רק בודק ב-GitHub אם יש גרסה חדשה, ומוריד משם עדכונים. הוא בודק גם כשהעדכונים האוטומטיים כבויים. כמו כל אתר, GitHub רואה את כתובת האינטרנט שלכם. ההקלטות וההגדרות לא נשלחות.
- **שמות.** השמות של משחקים ותוכנות שייכים לבעליהם, ואין להם קשר ל-RecDeck.

</div>

© 2026 Liran1025. All rights reserved, except in the noise suppression (see Credits).

## Credits

Noise suppression uses the DeepFilterNet3 model by Hendrik Schröter ([DeepFilterNet](https://github.com/Rikorose/DeepFilterNet), MIT license).
