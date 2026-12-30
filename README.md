<div align="center">
  <img src="icon.svg" width="112" alt="Pocket Solo icon: two tilted orange record rings around a bright center">
  <h1>Pocket Solo for Mac</h1>
</div>

Play music on your Mac with Spotify Connect. The controls and the next track stay in one small window. Click the cover to turn it over and see the queue, or open your library over it.

<p align="center">
  <img src="player.gif" width="320" alt="The record cover turns over to show five songs up next and turns back, then the library opens over it and closes">
  <br>
  <sub>Shown with fictional tracks.</sub>
</p>

**[Download Pocket Solo for Apple silicon](https://github.com/alexKov24/pocket-solo-releases/releases/latest/download/Pocket-Solo.dmg)** · [Release notes and checksum](https://github.com/alexKov24/pocket-solo-releases/releases/latest)

Requires macOS 13 or later on Apple silicon and Spotify Premium for setup.

## Install

1. Open **Pocket-Solo.dmg**. Drag **Pocket Solo** to **Applications** and eject the disk image.
2. Open Pocket Solo from Applications. This build is signed ad hoc and has not been notarized by Apple. If macOS can’t verify the developer, review [Apple’s guidance](https://support.apple.com/en-us/102445). Only if you trust the download, use **System Settings → Privacy & Security → Open Anyway** after the first launch attempt.
3. Click **Install Spotify Soloist** to allow Pocket Solo to download the playback engine directly from [Spotify](https://developer.spotify.com/personal/documentation/soloist/reference/downloads-and-updates) and keep it updated. Pocket Solo checks for updates daily and verifies Spotify’s signature before installation.
4. Click **Get a key**, generate a [personal Soloist API key](https://developer.spotify.com/dashboard/soloist), paste it into Pocket Solo, and click **Connect**. Keep your key private.
5. Allow local network access if prompted. In Spotify’s device picker, select **Pocket Solo** on the same network.

Press **⌘L** to open a Spotify link, **⌘Y** to see the queue, or **⌘B** to open your library.

Pocket Solo is an independent project and is not affiliated with Spotify. This repository hosts downloads and installation instructions.
