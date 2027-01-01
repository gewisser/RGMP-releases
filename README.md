<p align="center">
  <a href="https://rgmp.app"><img src="images/readme/en/banner.jpg" alt="RGMP: all your music in one player, sound tuned to you" width="800"></a>
</p>

<p align="center">
  <b>A free music player for macOS.</b><br>
  Files on your disk, your own Navidrome server, internet radio from around the world, YouTube and
  Yandex Music, in one native app with DJ mix, AirPlay and a 20-band equalizer.
</p>

<p align="center">
  <a href="https://rgmp.app"><b>rgmp.app</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/gewisser/RGMP-releases/releases"><b>Download</b></a>
  &nbsp;&middot;&nbsp;
  <a href="#the-first-launch">First launch</a>
  &nbsp;&middot;&nbsp;
  <a href="https://forum.rgmp.app/new-topic?category=rgmp/bugs">Report a problem</a>
  &nbsp;&middot;&nbsp;
  <a href="#translations">Translate</a>
</p>

<p align="center">
  <b>English</b> &middot; <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/github/v/release/gewisser/RGMP-releases?include_prereleases&label=version&color=D58019">
  <img alt="macOS 26 or later" src="https://img.shields.io/badge/macOS-26%20or%20later-333333">
  <img alt="Apple Silicon and Intel" src="https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-333333">
  <img alt="Free" src="https://img.shields.io/badge/price-free-D58019">
</p>

RGMP is for people who keep a music collection and care how it sounds. It plays your files, your
Navidrome server and internet radio side by side, tunes the sound with an equalizer that remembers
a curve for each pair of headphones, and keeps its library in step with your folders as they
change. If you used AIMP on Windows, it will feel familiar: RGMP was inspired by
[AIMP](https://aimp.ru) and borrowed features from it.

No account, no subscription, no ads.

<table>
  <tr>
    <td align="center"><h3>20</h3>equalizer bands</td>
    <td align="center"><h3>11</h3>built-in sound effects</td>
    <td align="center"><h3>45</h3>hotkey commands that work from any app</td>
    <td align="center"><h3>8</h3>formats to record radio to</td>
  </tr>
</table>

## Sound tuned to your ears

<p align="center">
  <img src="images/readme/en/equalizer.png" alt="The 20-band equalizer with a curve of its own for headphones" width="580">
</p>

An equalizer curve of its own for each output device: one for your headphones, another for your
speakers. All 20 bands switch by themselves when the sound goes to another device.

- Eleven built-in effects: echo, reverb, flanger, chorus, bass, stereo width, a low-pass and
  high-pass filter, speed, tempo, pitch and vocal suppression
- AudioUnit and VST3 effects in one chain over everything you play
- Loudness normalization, and silence removed at the edges and inside a track
- Soft pauses, stops and seeks

## Transitions the way a DJ does them

<p align="center">
  <img src="images/readme/en/mixing.png" alt="The DJ mix and fade settings" width="580">
</p>

DJ mix matches the tempo of the next track to the playing one without changing its pitch, lines up
the beats and bars, and passes the bass from one track to the other on a downbeat. A pair that
cannot be mixed cleanly gets an ordinary transition.

- DJ SYNC and the automatic move to the next track, separately for each playlist
- Ordinary crossfades, a pause between tracks, and fades, each as long as you set it
- A jingle plays to its end under the new track instead of being cut off (in test version 2.12 for
  now)

## Sound where you want it

<p align="center">
  <img src="images/readme/en/headphones.png" alt="The main window and the Listening window: one track in the speakers, another in the headphones" width="560">
</p>

The AirPlay button sends the player's sound to one or several receivers, while the Mac's other
programs keep playing where they did.

- Listen to any track in headphones while another plays through the speakers
- Change the output device from the menu bar, or with a hotkey from any app
- Exclusive mode: programs that were playing through the device go silent

## A library that keeps up with your folders

<p align="center">
  <img src="images/readme/en/library.png" alt="The library grouped by artist and album" width="760">
</p>

Add your music folders and the Local Files tab shows them in ten groupings. A new file turns up by
itself, and one renamed in Finder keeps its play count and its rating.

- Search across the whole collection, play counts, and ratings written into the file's tags
- Albums with a CUE sheet: one FLAC, APE, MP3 or WavPack file opens as separate tracks
- A tag editor
- An internet radio catalog by country, language and genre, and recording a station to eight formats
- Converting tracks to eight formats (in test version 2.12 for now)

## Playlists that build themselves

<p align="center">
  <img src="images/readme/en/smart.png" alt="A smart playlist's rule, with a preview of what it takes in" width="420">
</p>

A smart playlist takes tracks from folders and playlists by a rule: by genre, year, rating, play
count and other fields, with a sort order and a limit. A file dropped into one of its folders turns
up in it a second or two later.

- Tabs, and groups by folder, artist or album
- A play queue drawn from any playlist
- A five-star rating right in the row
- A checkbox per track: it stays in the playlist but is not played
- Drag tracks into Finder, a browser and other apps (in test version 2.12 for now)

## Your own server, radio and links

<p align="center">
  <img src="images/readme/en/navidrome.png" alt="The Navidrome tab of the library: albums from your own server" width="760">
</p>

The [Navidrome](https://www.navidrome.org/) plugin plays music from your own server alongside your
files, downloads albums and playlists to listen offline, and keeps stars, favorites and playlists in
step both ways.

- Navidrome: quality chosen by the network, playback resumed after a dropout
- YouTube and YouTube Music by link
- Yandex Music: links, playlist import, FLAC
- A scrobbler for Last.fm and ListenBrainz

## Pictures to the music

<p align="center">
  <img src="images/readme/en/projectm.png" alt="The visualization window with a projectM preset" width="400">
  &nbsp;&nbsp;
  <img src="images/readme/en/spectrum.png" alt="The visualization window with the built-in Spectrum" width="400">
</p>

A visualization window of its own: resize it, move it to a second display or take it full screen.
The built-in Spectrum draws bars with falling peaks, and the projectM plugin adds thousands of
Milkdrop presets.

- Follows the music, not the volume: the equalizer shows, a turned-down volume does not
- Presets change by themselves, every 30 seconds by default
- Search the presets, and leave whole themes out

## At home on the Mac

<p align="center">
  <img src="images/readme/en/main.png" alt="The main window: a playlist grouped by album, the artwork and the playing track's waveform" width="300">
  &nbsp;&nbsp;
  <img src="images/readme/en/menubar.png" alt="The menu of RGMP's menu bar item" width="240">
</p>

A menu bar item, the media keys, Control Center and Now Playing, a mini player and 45 commands for
hotkeys: each takes one key that works from any app and another for the player's window.

- Volume by the mouse wheel over the menu bar icon
- Light, dark or system appearance, a color of your own, window scale from 90 to 150%
- Five interface languages: English, Russian, German, French and Japanese, and open
  [translations](#translations)
- Apple Silicon and Intel, macOS 26 or later

## An AI assistant at the controls

<p align="center">
  <img src="images/readme/en/mcp.png" alt="The MCP server plugin's page in RGMP's settings" width="580">
</p>

The built-in MCP server lets an assistant that can connect to MCP servers run the player: start a
track, find music in the library, build a playlist or a smart playlist, adjust the equalizer. It is
off by default.

- A ready-made setup line for each assistant
- Edits tags only after asking, and can put the old ones back
- If the player is closed, the assistant starts it, without a window

## Plugins

They install from inside the player, Settings -> Plugins -> Add-ons, with one button. Each one is
verified with the same signing key as the player's updates, and updates by itself.

| Plugin | What it does |
| --- | --- |
| Navidrome | Plays the music of your own Navidrome servers |
| YouTube Support | YouTube videos, playlists and channels by link, with covers, and new videos as they come out |
| Yandex Music | Yandex Music tracks, albums and playlists, by link or imported from your account |
| Scrobbler | Sends the tracks you listen to to Last.fm and ListenBrainz |
| projectM | Milkdrop visualization: thousands of presets in the Visualization window |

## Privacy

RGMP sends anonymous usage statistics and crash reports, so that what gets worked on is what people
actually use. Either can be switched off in Settings -> Player -> Privacy. Track titles, tags and
artwork, file paths and folder names, playlist names, station addresses and the names of your
output devices are never sent. The whole story is the
[Privacy Policy](https://rgmp.app/privacy).

## Getting it

1. Download the `.dmg` from [rgmp.app](https://rgmp.app) or from
   [Releases](https://github.com/gewisser/RGMP-releases/releases).
2. Double-click it. A window opens with RGMP in it, next to your Applications folder.
3. Drag RGMP across, then eject the disk image.

The `.zip` next to the image is what an installed copy downloads when it updates itself, so there
is no reason to take that one by hand.

macOS 26 or newer. Universal build: Apple Silicon and Intel. On the
Releases page, a test version is marked "Pre-release".

## The first launch

RGMP is ad-hoc signed and is **not** notarized, so macOS refuses to open it the first time. That is
expected, and it happens once:

1. Double-click RGMP. macOS shows a window saying "RGMP.app Not Opened", with two buttons. Click
   "Done". The blue "Move to Trash" is the default button: Return presses it, and RGMP goes to the
   Trash.
2. System Settings -> Privacy & Security, the Security section -> "Open Anyway". The button stays
   there for about an hour after the attempt to open RGMP.
3. Confirm with your account password. If macOS asks "Open RGMP.app?", click "Open".

The same thing in one Terminal command:

```
xattr -dr com.apple.quarantine /Applications/RGMP.app
```

## Updating

The second time RGMP is opened, it asks whether it may check for new versions by itself. If you
agree, it checks this repository once a day. You can also ask it to check at any time: "Check for
Updates..." in the application menu, or the Updates pane in its settings.

Every update is verified against a signing key built into the copy you already have, so an archive
that has been altered on the way will not install. That check is not Apple's, and it does not make
the build notarized; what it does mean is that an update can only come from whoever holds the key
this build was published with.

Test versions go to a channel of their own. A copy installed from a test version is offered the
test versions that follow as well; any other copy only gets released versions. "Update to" in the
same settings pane switches between the two.

## Reporting a problem

Bug reports, questions and suggestions go to the [forum](https://forum.rgmp.app). In RGMP, Help ->
Report a Problem opens a [bug report](https://forum.rgmp.app/new-topic?category=rgmp/bugs) there with
the version, macOS and the Mac already filled in, and shows the log in Finder, ready to be dragged
into it. Otherwise the About RGMP window, the first item of
the RGMP menu, shows all three, and they can be copied from there.

The log is at `~/Library/Application Support/gewisser.rgmp/Logs/RGMP.log`. Attaching it to a bug
report usually saves a round of questions.

If you would rather stay on GitHub, [issues](https://github.com/gewisser/RGMP-releases/issues/new/choose) are read as well.

## Translations

Every string of the player and its plugins is in [localization](localization), one file per
language. RGMP speaks English, Russian, German, French and Japanese; a wrong word in any of them
can be fixed, and a new language can be added, with a pull request. The next version of the player
ships it, and a partial translation is welcome: what is not translated yet shows in English.
[localization/README.md](localization/README.md) says how.

---

This repository carries the downloads, the update feed and the interface's strings of RGMP; the
player's source code is not here.
