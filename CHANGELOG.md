# Changelog

## 0.8.1
- **Panels look right:** the queue, search and library panels now show the song's background behind them, not your Windows wallpaper.
- **Cleaner controls:** previous and next are just the icon, without the circle.

## 0.8.0
- **Animated lyrics styles:** pick one in *Settings → Lyrics → Style*. **Classic** (the current look) stays the default.
  - **Cinematic:** letters come into focus, like a film title.
  - **Kinetic:** words snap in from every side and pulse to the beat.
  - **Particles:** the line is a cloud of dots that morphs into the next line.
  - **Wave:** a wave keeps rolling through the line.
  - **Letter Rain:** letters fall into place and bounce.
  - **Floating Words:** words float at different depths.
  - **3D Cube:** the line turns like the face of a cube.
  - **Glitch:** colour-split cuts, and a small glitch now and then.
  - **Disintegration:** the line turns to dust and the next one forms from it.
- The styles run on the graphics card and pause when the music stops or an app covers the desktop. With *Reduce animations* on, lyrics keep the Classic look.

## 0.7.4
- **No more jumping on track change:** the cover and the controls bar stay in place when you skip songs. Whim waits for the next song's lyrics (and fetches them in advance), and only moves the cover to the center when a song has no lyrics.
- Long artist lists stay on one line next to the lyrics.
- The volume button says **Mute** / **Unmute**.

## 0.7.3
- **Open Spotify** button next to the queue, and the official Spotify logo under the song.
- **Like** now uses Spotify's **+** button (a green check when the song is in your Liked Songs).
- **Privacy:** new [privacy policy](PRIVACY.md), also in *Settings → About*. Signing out now deletes your Spotify data from this PC (login, saved lyrics, log).
- Saved lyrics are kept for 7 days at most, and the diagnostics log no longer has song names.
- Only the latest version can be downloaded; older versions ask you to update.

## 0.7.2
- **Shuffle stays on** when you play something new.
- **More of the same vibe:** with shuffle on, a song from search is followed by more from that artist and the artists they work with, shuffled, instead of its album.

## 0.7.1
- **Smoother lyrics:** short lines show whole at once, and words are timed by their length, so fast lines no longer flash by.
- **Desktop bar:** follows the cover while it slides, and its see-through background keeps up with track changes.

## 0.7.0
- **New logo:** Whim has a new W logo (app, installer, tray, this page).
- **Controls bar on the desktop:** the record is gone. A bar right under the song has shuffle, previous, play/pause, next, like, volume, progress, add to a playlist, search, library and the queue. It looks see-through. Panels open above it.
- **New settings window:** Mac-style look, frosted glass on Windows 11 (solid on Windows 10), switches, sliders and menus. Display picker, keep screen awake, check for updates and quit are there too.
- **Custom neon:** gradient of 1 to 4 colours with colour wheels, brightness and a draggable bar for how much each colour takes; 10 ready-made styles; glow; animation: music sync, spinning, pulse or still.
- **Neon only on the desktop (optional):** the neon fades out when an app covers the whole desktop and fades back in quickly.
- **Lyrics:** 10 fonts and small, medium or large sizes.
- **Quick search (Ctrl+Alt+S):** frosted glass look.
- **Previous button like Spotify:** one press restarts the song; a second press within 3 seconds goes to the previous one.
- **Queue:** the first song in *Up next* now plays when you click it, and the clicked song leaves the list at once instead of sliding to the top.
- **Brown covers:** the neon follows the brown instead of a pale cyan.
- **Updates are required:** older versions stop working and ask you to install this one. Whim 0.6.x updates itself, so most people won't notice.

## 0.6.11
- **Add to queue from quick search (Ctrl+Alt+S):** each result has an add-to-queue button. It turns into a green check once added, and the bar stays open so you can add several songs.
- **No more messages over the player card** (like "Playing: ..." or "Added to queue").

## 0.6.10
- **Adding to the queue works again after Whim sat idle:** after a few hours paused, adding a song to the queue failed. Whim now reconnects to Spotify by itself and adds it.
- After reconnecting, what you were listening to comes back (still playing if it was). If you're listening on your phone, Whim leaves it there.

## 0.6.9
- **Songs play again after Whim sat idle:** after a few hours paused, clicking a song in search, in quick search (Ctrl+Alt+S) or in your library did nothing until you restarted Whim. Whim now reconnects to Spotify by itself and plays the song.
- Shuffle and play/pause recover the same way.

## 0.6.8
- **The card slides out of the record:** hover the record and the card comes out of it like a drawer, with everything on it sliding out from behind the record. It tucks back in when it closes.
- **No more blue strip:** the flash that showed up while the card, the panels or a message opened is gone.
- **Smoother panels:** the library switches between playlists and songs at once, and search results fade in together instead of one by one.
- The play/pause icon now crossfades, and the buttons give a light press feedback.
- **Reduce animations:** new switch in *Settings → General*. Whim now animates even when Windows' animation effects are off; use this switch if you want less movement.
## 0.6.7
- **Terms of use in the installer:** new installs now show the terms (English and Portuguese) and need you to tick *I accept the terms* before installing. They explain that Whim is unofficial and that using it, especially with a Free account, can get your Spotify account limited or banned. Updates skip this page.

## 0.6.6
- **Quick search bar:** press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> anywhere to open a search bar in the middle of the screen. Type a song, pick it with the arrows and Enter (or click it) and it plays. <kbd>Esc</kbd> or clicking away closes it.
- **Waves shortcut:** <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>W</kbd> turns the neon waves on and off (the neon stays on). Both new shortcuts can be changed in the settings.
- **Play now from the queue:** click a song in *Up next* and it starts right away; the rest of the queue and the playlist stay as they were.
- The queue now updates by itself when the song changes.
- The record's card always closes when you click outside it, and hides when the mouse leaves even after clicking the record.
- Whim now installs to its own folder (`Programs\whim`).

## 0.6.5
- **Whim is now in English:** every screen, button, message and the tray menu.
- Updates now come from the new home of the project, `akrysz-exe/whim-releases`.

## 0.6.4
- **Free accounts now get the library on the record:** browse your playlists and Liked Songs, play a whole playlist or start from a given song, and add songs to your playlists. The queue is still Premium-only.

## 0.6.3
- **Free accounts:** the Spotify login window no longer disappears when you go to type the code sent by email.

## 0.6.2
- **Free accounts:** if you still need to log in to the Spotify player, the record tells you and has a button to open the login window (also in the tray menu). No more restarting Whim.
- The web player reopens by itself if its window disappears.

## 0.6.1
- Internal improvements to the auto-updater.

## 0.6.0 — automatic updates
- Whim now updates itself. It checks for new versions on start and every 4 hours, downloads them in the background and installs them when you close it. You can also update right away from the tray menu.

## Before 0.6
- **Neon in the album's true colours.** Skin, hair and wood tones no longer turn orange. Black-and-white covers give a silver neon.
- **Reliable shortcuts.** One press is always one action, even on keyboards that "bounce". The app no longer freezes for half a second when the music resumes.
- **Volume shortcuts:** <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd>.
- **A big record, fixed in the corner** of the desktop, with a card that slides smoothly out of it.
- **Monitor choice** in the tray menu for anyone with more than one, including portrait monitors.
- **Adjustable neon wave height.**
- **Playlists:** clicking a playlist opens its songs; ▶ plays all of it.
- **Lyrics always in sync,** at 100 fps.
- **Much lighter:** animations pause when a game or a window covers the screen, and the backdrop and neon use far less CPU and memory.
- **A new minimal look** for the record and Settings. Your Spotify profile picture shows on the account.
