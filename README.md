# Discord AltStore Source

<p><a href="https://github.com/AlfaActa/discord-altstore-source/actions/workflows/update-source.yml"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FAlfaActa%2Fdiscord-altstore-source%2Fmain%2Fbadge.json&amp;style=flat-square&amp;cacheSeconds=300" alt="Update Source"></a>&nbsp;&nbsp; <a href="source.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FAlfaActa%2Fdiscord-altstore-source%2Fmain%2Fsource.json&amp;query=%24.apps%5B0%5D.versions.length&amp;label=Discord%20Versions&amp;labelColor=5865F2&amp;color=4F545C&amp;style=flat-square" alt="Discord Versions"></a>&nbsp;&nbsp; <a href="source.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FAlfaActa%2Fdiscord-altstore-source%2Fmain%2Fsource.json&amp;query=%24.apps%5B0%5D.versions%5B0%5D.version&amp;label=Last%20Version&amp;labelColor=5865F2&amp;color=4F545C&amp;style=flat-square" alt="Last Version"></a>&nbsp;&nbsp; <a href="https://github.com/AlfaActa/discord-altstore-source/releases"><img src="https://img.shields.io/github/downloads/AlfaActa/discord-altstore-source/total?style=flat-square&amp;logo=github&amp;label=Downloads&amp;labelColor=5865F2&amp;color=4F545C" alt="Downloads"></a>&nbsp;&nbsp; <a href="https://github.com/AlfaActa/discord-altstore-source/releases"><img src="https://img.shields.io/github/release-date/AlfaActa/discord-altstore-source?style=flat-square&amp;label=Last%20Release%20Date&amp;labelColor=5865F2&amp;color=4F545C" alt="Last Release Date"></a></p>

Unofficial AltSource feed for the standard Discord App Store IPA. The updater gets it from [Eevee IPA Decrypter](https://t.me/eeveedecrypterbot) and makes no tweaks or other changes.

Works with KSign, AltStore Classic, SideStore, Scarlet, ESign, Feather, GBox, and TrollStore. Sideloadly can install an IPA from a release, but it cannot add this source URL. AltStore PAL is not supported.

## Source URL

Add this URL to your signing app:

```text
https://raw.githubusercontent.com/AlfaActa/discord-altstore-source/main/source.json
```

## Run locally

Asking Eevee for the IPA needs the packages in `requirements.txt` and the `TELEGRAM_API_ID`, `TELEGRAM_API_HASH`, `TELEGRAM_SESSION`, and `EEVEE_BOT_ID` environment variables.

To ask Eevee for the IPA and update the local source:

```powershell
python -m pip install -r requirements.txt
python updater.py update "https://apps.apple.com/app/id985746746"
```

To use an IPA you already downloaded:

```powershell
python updater.py update --ipa "C:\path\to\Discord.ipa" "https://apps.apple.com/app/id985746746"
```

A local update rewrites `source.json`. Publishing the IPA as a GitHub release is done by the Update source workflow.

## Trust

The updater checks the bundle ID, metadata, archive safety, SHA-256, entitlements, and privacy keys. Eevee remains a third-party trust boundary. This project is not affiliated with Discord, Apple, or Eevee.
