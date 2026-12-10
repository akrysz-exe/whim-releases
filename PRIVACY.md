# Whim — Privacy Policy

**Last updated: 10 December 2026**

Whim is a desktop music screen for Spotify, made by one person as a personal project. This page explains
what Whim does with your data. It is short because Whim keeps almost nothing.

## What Whim does not do

- **No account, no sign-up.** There is no Whim server.
- **No analytics, no tracking, no ads.** Whim never sends usage data to the author.
- Nothing is sold or shared for advertising.

## What stays on your computer

Everything below is stored in `%APPDATA%\Whim` and never leaves your PC:

| Data | Why | How long |
| --- | --- | --- |
| Spotify login token, encrypted with Windows' own protection | so you don't sign in every time | until you sign out |
| Lyrics already fetched (one file per song) | so the same song doesn't hit the lyrics service again | 7 days at most |
| `diagnostics.log` — technical messages only (no song, artist or playlist names) | to find bugs | latest 512 KB |
| Your settings (display, colours, shortcuts…) | to remember how you set Whim up | until you uninstall |

**Signing out deletes all of it at once**: the login token, the cached lyrics, the log and the Spotify web
session. Uninstalling Whim removes the `%APPDATA%\Whim` folder.

## What leaves your computer, and to whom

Whim talks only to services it needs to work:

- **Spotify** (`api.spotify.com`, `open.spotify.com`): the account, playback commands and song data you see.
  Spotify handles this under its own [Privacy Policy](https://www.spotify.com/legal/privacy-policy/).
- **LRCLIB** (`lrclib.net`), for lyrics: the song's title, artist, album and duration are sent as a search
  query. Nothing about you or your account is sent.
- **GitHub** (`github.com`, `objects.githubusercontent.com`): checking for updates and downloading them.
  GitHub sees your IP address, as any website would.

## Your choices

You can use Whim without lyrics, and you can sign out at any time (Settings → Spotify account → sign out),
which deletes your Spotify data from this computer.

## Children

Whim is not directed at children under 13 (or the minimum age for Spotify in your country, if higher).

## Changes

If this policy changes, the date at the top changes too, and the new version is published at this address.

## Contact

Questions or requests about your data: open an issue at
[github.com/akrysz-exe/whim-releases/issues](https://github.com/akrysz-exe/whim-releases/issues).

---

Whim is not affiliated with, endorsed by or supported by Spotify.
