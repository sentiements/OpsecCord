<p align="center">
  <img src="icon.png" width="128" alt="OpsecCord icon">
</p>

<h1 align="center">OpsecCord</h1>

<p align="center">
  An unofficial, lightweight Discord client for Windows, written in Rust.
</p>

<p align="center">
  <a href="https://github.com/sentiements/OpsecCord/releases/latest"><b>Download the latest version</b></a>
</p>

<!-- Put a screenshot here: click the pencil, delete this line and paste your picture. -->

Discord's own app is a web page running inside a browser engine. OpsecCord draws its window itself, so it stays light, and popular plugins are already built in.

> [!WARNING]
> OpsecCord is not made by Discord and has no connection to it. Discord's terms don't allow third-party clients, and using one can get your account banned. Use it at your own risk.

## Features

**Chat**
- DMs, group chats, servers, threads and forums
- Replies, reactions, forwarding, polls, GIFs, stickers and voice messages
- Messages that mention you are highlighted
- Search with previews of pictures and files
- Plays MP3, WAV, FLAC and other audio files right in the chat

**Calls and screen share**
- Voice calls, cameras and screen share, with sound
- A stream you're watching shrinks into a corner when you open another chat
- Extra help for quiet or cheap microphones: volume boost, automatic sensitivity and gain control
- Mute or change the volume of each person, or of a stream

**Looks**
- Dark theme made for black screens
- Your own background picture, colors and chat box glow
- Avatar decorations, animated profiles and Discord-style emoji

**Plugins, built in**
- MessageLogger, FakeNitro, SilentTyping, ShowMeYourName, PlatformIndicators, ShowHiddenChannels, ClearURLs and more
- Turn each one on or off in **Settings > Plugins**

**Updates**
- OpsecCord tells you when there's a new version and installs it when you click **Update**

## Install

You need Windows 10 (version 2004 or later) or Windows 11, 64-bit.

1. Go to the [latest release](https://github.com/sentiements/OpsecCord/releases/latest).
2. Download `OpsecCord-setup.exe` and run it.
3. Sign in with your email and password, or scan the QR code with the Discord app on your phone.

If you don't want to install anything, download `OpsecCord-portable.zip`, unzip it and open `OpsecCord.exe`.

Windows may show "Windows protected your PC", because the installer isn't signed with a paid certificate. If you trust the download, click **More info**, then **Run anyway**.

## Privacy

- OpsecCord has no server of its own and collects nothing about you. It talks directly to Discord.
- You sign in on Discord's own page, so OpsecCord never sees your password.
- Your login is kept in the Windows Credential Manager on your PC.
- It checks this page for updates when it starts and every 6 hours. You can turn that off in **Settings > About and updates**.
- It asks before using an outside service, for example to translate a message or to share a file that's too big for Discord.

## Questions

**Can I get banned for using this?**
It's possible. Discord doesn't allow third-party clients. Don't use it on an account you can't afford to lose.

**Does it work on Mac, Linux or phones?**
No, only on Windows.

**Something is broken. Where do I say so?**
Open an [issue](https://github.com/sentiements/OpsecCord/issues) and describe what happened. Never post your token or password there.

## Source code

The full source code of each version is in its release, as `OpsecCord-source.zip`. The `README.md` inside explains how to build it.

## Credits and license

OpsecCord is made by [sentiements](https://github.com/sentiements) With inspiration from a friend [DisCol](https://github.com/DamiX455/DisCol) by Drakco_L.

Copyright (C) 2026 Drakco_L. Changes for OpsecCord are listed in `OPSECCORD.md`, inside the source code.

It's free software under the [GNU General Public License v3.0](LICENSE). It comes without any warranty.

Many plugins are rewritten versions of ideas from [Vencord](https://github.com/Vendicated/Vencord). Emoji pictures are from [Twemoji](https://github.com/jdecked/twemoji) (CC-BY 4.0). The other libraries and fonts are listed in `THIRD-PARTY-LICENSES.txt`, which comes with the app.

Discord is a trademark of Discord Inc.
