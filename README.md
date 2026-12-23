# YouTube-Desktop-Playlist-Grid
Display YouTube playlists in a three-column grid layout, including Watch Later, personal playlists, and public playlists. Available as a Userscript and Chrome Extension.

## Watch later

Before

<img src="https://github.com/peteramir/YouTube-Desktop-Playlist-Grid/blob/main/Watch_later_Before.png" alt="Watch_later_Before">

After

<img src="https://github.com/peteramir/YouTube-Desktop-Playlist-Grid/blob/main/Watch_later_After.png" alt="Watch_later_After">

## Playlist

Before

<img src="https://github.com/peteramir/YouTube-Desktop-Playlist-Grid/blob/main/Before_playlist.png" alt="Before_playlist">

After

<img src="https://github.com/peteramir/YouTube-Desktop-Playlist-Grid/blob/main/After_playlist.png" alt="After_playlist">

## Installation

Choose one of the following options. Once installed, refresh any open YouTube tabs and open a playlist page such as Watch Later.

### Option 1 · Userscript (recommended)

1. Install a userscript manager such as Tampermonkey.
2. Find YouTube Desktop Playlist Grid on Greasy Fork and open the entry by masterme.
3. Click Install this script and confirm the installation in your userscript manager.
Keep automatic updates enabled in your userscript manager to receive fixes when YouTube changes its layout.

### Option 2 · Chrome extension (Manifest V3)

The extension uses only CSS and runs no background scripts.
1. Open Releases and download the extension ZIP from Assets.
2. Extract the ZIP to a folder you can keep on your computer.
3. Open chrome://extensions in Chrome or brave://extensions in Brave.
4. Enable Developer mode and click Load unpacked.
5. Select the folder containing manifest.json and playlist.css.
To update the extension, replace both files in that folder with the latest release, click Reload on the extension card, and refresh YouTube.

📺 Watch YouTube on a Samsung TV?
Playlist Grid is designed for YouTube’s desktop playlist pages. The playlist panel beside a playing video and YouTube’s TV interface keep their original layouts.
For Samsung TVs, check out my TizenTube fork. I tested it on Tizen 4.0. It includes one-tap seeking, playback recovery after an accidental exit, and word-by-word subtitles.

⚠️ Disclaimer
This is an independent, open-source project. Google and YouTube have no affiliation with it and do not endorse it. All trademarks belong to their respective owners.
License
Released under the MIT License.
