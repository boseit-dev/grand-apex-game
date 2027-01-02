<p align="center"><a href="https://grandapex.vercel.app"><img src=".github/banner.jpg" alt="Grand Apex: A Formula-style racing game with 24 circuits, a driver career, live commentary and a race engineer." width="100%"></a></p>

<p align="center"><b>A free desktop game for Windows and macOS by <a href="https://boseitstudio.vercel.app">Boseit Studio</a>.</b> It is not a browser game.</p>
<p align="center"><a href="https://grandapex.vercel.app"><b>Website</b></a> · <a href="https://grandapex.vercel.app/download"><b>Download</b></a> · <a href="https://boseit.itch.io/grand-apex"><b>itch.io</b></a> · <a href="https://www.youtube.com/watch?v=spRPAalK7XM"><b>Trailer</b></a> · <a href="https://github.com/boseit-dev/boseit-builds/releases?q=grand-apex"><b>All releases</b></a></p>

> [!NOTE]
> This is the public showcase for Grand Apex. The game is free to play but it is not open source: the source code is private, and this repository holds no game code. Downloads come from [boseit-builds](https://github.com/boseit-dev/boseit-builds).

## Download

Latest version: **<!-- sync:version:grand-apex -->2.0.1<!-- /sync -->**, released <!-- sync:date:grand-apex -->31 December 2026<!-- /sync -->.

<!-- sync:downloads:grand-apex -->
| Build | Download | Size |
|---|---|---|
| Windows (64-bit, zip) | [GrandApex-2.0.1-windows-x64.zip](https://github.com/boseit-dev/boseit-builds/releases/download/grand-apex-2.0.1/GrandApex-2.0.1-windows-x64.zip) | 248 MB |
| macOS (Apple silicon and Intel) | [GrandApex-2.0.1-macos-universal.zip](https://github.com/boseit-dev/boseit-builds/releases/download/grand-apex-2.0.1/GrandApex-2.0.1-macos-universal.zip) | 319 MB |
<!-- /sync -->

Installed copies update themselves. Installing steps are [below](#installing).

<details><summary>SHA-256 checksums</summary>

<!-- sync:checksums:grand-apex -->
| File | SHA-256 |
|---|---|
| `GrandApex-2.0.1-windows-x64.zip` | `1ab6cc7c1638a84ad1952f5e08f380291ad828ad8b7220c80005c824fec1caac` |
| `GrandApex-2.0.1-macos-universal.zip` | `edb15e2bc3ef48437c10fe7b62bccfac15e522f794de6bf43e5d812ed5f70f20` |
<!-- /sync -->

To check a download on a Mac, run `shasum -a 256` followed by the file name in Terminal. On Windows, run `certutil -hashfile` followed by the file name and `SHA256` in Command Prompt. The result should match the table.
</details>

## Trailer

<a href="https://www.youtube.com/watch?v=spRPAalK7XM"><img src="https://img.youtube.com/vi/spRPAalK7XM/maxresdefault.jpg" alt="Grand Apex official trailer on YouTube" width="100%"></a>

## Screenshots

<img src="screenshots/01-start-grid-danube-grand-prix.jpg" alt="Grand Apex: start grid danube grand prix" width="49%"> <img src="screenshots/02-wheel-to-wheel-battle-dusk.jpg" alt="Grand Apex: wheel to wheel battle dusk" width="49%"> <img src="screenshots/03-race-hud-cockpit-paulista-grand-prix.jpg" alt="Grand Apex: race hud cockpit paulista grand prix" width="49%"> <img src="screenshots/04-night-race-neon-strip-grand-prix.jpg" alt="Grand Apex: night race neon strip grand prix" width="49%"> <img src="screenshots/05-pit-stop-crew-at-work.jpg" alt="Grand Apex: pit stop crew at work" width="49%"> <img src="screenshots/06-storm-chase-ise-bay-grand-prix.jpg" alt="Grand Apex: storm chase ise bay grand prix" width="49%">

<img src="screenshots/grand-apex-gameplay-1.gif" alt="Grand Apex gameplay clip 1" width="49%"> <img src="screenshots/grand-apex-gameplay-2.gif" alt="Grand Apex gameplay clip 2" width="49%">

**Grand Apex** is a free downloadable desktop game for Windows and macOS by Boseit Studio. It is not a browser game, and it has no in-game purchases.

Race a full season of a Formula-style championship on 24 circuits against 22 drivers from 11 fictional teams, with live commentary, a race engineer on the radio, pit stops, safety cars, stewards and replays. Every team, driver, sponsor and event is fictional, and the game isn't affiliated with Formula 1 or the FIA.

## Features
- 24 circuits and 22 drivers from 11 fictional teams
- Grand Prix, Championship, Driver Career and Time Trial modes
- Race weekends where you walk the garage, paddock and grid, and talk to your engineer and the press
- Driving Academy: 18 lessons and one for every circuit, with demonstrations and medals
- A new challenge every day and every week, with a leaderboard
- Two-player split-screen, online races for up to 22 drivers, and races over a local network
- Ranked races, public rooms, online championships and lap records
- Live commentary, and a race engineer you can talk to on the radio
- Pit stops, safety cars, stewards and incident replays
- Six weather types, including rain that changes grip
- ERS modes, fuel mix and brake bias
- Broadcast mode with a TV director, highlights videos up to 4K, telemetry and photo mode
- Share your liveries, helmets, race suits and wheel displays with other players
- Keyboard, gamepad and steering wheel support

## Multiplayer

Grand Apex has three ways to race with others:
- **Split-screen:** two players on one computer.
- **Online races:** up to 22 drivers in a room with a code or invite link, no account needed. Ratings, ranked races, online championships and lap records need a free Boseit account. Voice chat between players is optional and off by default; it connects players' computers directly, so they can see each other's IP address. There is no text chat.
- **Local network:** race over your own network.

Single-player races work fully offline with no account.

## Platforms and system requirements
- **Windows:** Windows 10 or 11, 64-bit. Minimum: dual-core 2.5 GHz, 8 GB RAM, WebGL 2 graphics (Intel UHD 620 or better). Recommended: quad-core 3 GHz, 16 GB RAM, GTX 1060 / RX 580 or better.
- **macOS:** macOS 13 Ventura or later. One universal download covers Apple silicon and Intel. Minimum 8 GB RAM; Apple silicon with 16 GB recommended.
- **Storage:** about 1 GB free.
- **Internet:** not needed for single-player races. It is used for online races, the race engineer's spoken answers, cloud saves, update checks and bug reports.
- A 64-bit Linux build is also available as an extra download on the official website. Phones and tablets aren't supported.

## Controls
- Throttle: W or Up. Brake: S or Down. Steer: A / D or Left / Right
- Shift up / down: E / Q
- Slip wing: F. Overtake boost: R. ERS mode: X
- Pit strategy menu: M. Pit limiter: L. Box: P
- Brake bias forward / rearward: [ and ]
- Talk to the engineer: hold V. Engineer update: T. Online voice chat: hold Z
- Change camera: C. Look back: B. Show or hide HUD: H. Instant replay: Y
- Reset car to track: Backspace. Pause: Esc

These are the defaults, and every keyboard action can be rebound in Settings. Gamepads work out of the box: the left stick steers, RT and LT are throttle and brake, and View / Back opens the pit strategy menu. Steering wheels and pedals are supported, with a calibration screen in Settings.

## Accessibility
- Every keyboard action can be rebound in Settings → Controls.
- Gamepads work out of the box. Steering wheels and pedals are supported, with a calibration screen.
- Text size, colour-blind colours, subtitles, reduced motion, and switches instead of held buttons.
- Race setup lets you choose AI skill, damage and assists.
- Graphics presets start at Low, so older computers can turn down shadows, reflections and crowds.

## Installing

Grand Apex isn't code-signed or notarised, so Windows SmartScreen and macOS each show a warning the first time you open it. That means the file has no publisher certificate, not that a problem was found. You only need to approve it once.

### Mac
- Download the .zip for your Mac, double-click it and move the app to Applications.
- The first time, right-click (or Control-click) the app and choose Open, then Open again.
- If macOS still blocks it, go to System Settings, then Privacy & Security, and click Open Anyway.

### Windows
- Right-click the .zip and choose Extract All, into a new folder.
- Run GrandApex.exe.
- If SmartScreen says "Windows protected your PC", click More info, then Run anyway.

## FAQ

### Is Grand Apex free?

Yes. There are no in-game purchases.

### Is it a browser game?

No. It is a downloadable desktop game. There is no browser version.

### Do I need an account?

No. Everything works offline without one. A free Boseit account adds cloud saves, ratings, ranked races, online championships and leaderboards, and the same account works in every Boseit game.

### Why does my Mac or PC warn me when I open it?

The game is not code-signed on Windows, and on Mac it is ad-hoc signed only, not notarised by Apple. The warning means the file has no publisher certificate, not that a problem was found. On Mac, right-click the app, choose Open, then Open again. If it is still blocked, use System Settings → Privacy & Security → Open Anyway. On Windows, click More info, then Run anyway.

### Does it update itself?

Yes. It checks for a new version when it starts and downloads it in the background. Nothing restarts on its own, so you choose when to update.

### Are the teams and drivers real?

No. Every team, driver, sponsor and event is fictional. The circuits are based on real places, built from OpenStreetMap and NASA elevation data.

### Where are my saves?

On your computer. If you sign in, a cloud copy is kept too, but the copy on your computer is the real one and the cloud copy never overwrites it without asking.

## Free Boseit account

You can play offline without an account. A free Boseit account adds cloud saves, ratings, ranked races, online championships and leaderboards, and the same account works in every Boseit game.

## Support and bug reports

Send a bug report from the main menu, Settings or the crash screen in the game. You can also use the [Grand Apex support page](https://grandapex.vercel.app/support) or the [Boseit Studio support page](https://boseitstudio.vercel.app/support). To delete your Boseit account, see [account deletion](https://grandapex.vercel.app/account-deletion).

## Credits and licences

Grand Apex is an original game made by Boseit Studio (Aarush). It uses work from others, listed on the [credits page](https://grandapex.vercel.app/credits):
- Circuit geometry © OpenStreetMap contributors (ODbL). Elevation from NASA SRTM (public domain).
- Car model based on “2025 F1 CAR” by Abu Saif (CC BY 4.0). Cockpit steering wheel by OscarContrerasLithgow (CC BY 4.0). Gloves and arms by JUST (CC BY 4.0).
- Pit crew, marshals, podium people and fans: Microsoft Rocketbox Avatar Library (MIT). Textures and skies from Poly Haven (CC0), façades from ambientCG (CC0).
- Commentary voice made with Kyutai Pocket TTS (CC BY 4.0). Race engineer voice made with Kokoro-82M by hexgrad (Apache-2.0).
- Engine sound based on “Race Car” by u_xg7ssi08yr (Pixabay Content License).
- three.js (MIT), including its DRACO decoder (Apache-2.0). supabase-js (MIT). Saira and Saira Condensed by Omnibus-Type (SIL Open Font License 1.1).

## Privacy

There are no ads and no tracking, and nothing is sold. Without an account your progress stays on your device. With a Boseit account, the game stores your email, username, display name, optional picture and cloud saves. Bug reports include what you write and basic system details. Talking to the race engineer by voice is optional and off until you allow the microphone: a short recording of each thing you say is sent to the Grand Apex server and turned into text by Groq's speech recognition, and the text plus a race snapshot is used to write the reply. Recordings, text and replies are not stored. With an account, online race results, published designs and challenge scores are stored too. Read the [Grand Apex privacy policy](https://grandapex.vercel.app/privacy) and [terms](https://grandapex.vercel.app/terms).

## Version history

<!-- sync:history:grand-apex -->
| Version | Released | Release notes |
|---|---|---|
| 2.0.1 | 31 December 2026 | [What's new in 2.0.1](https://github.com/boseit-dev/boseit-builds/releases/tag/grand-apex-2.0.1) |
| 1.8.8 | 15 December 2026 | [What's new in 1.8.8](https://github.com/boseit-dev/boseit-builds/releases/tag/grand-apex-1.8.8) |
| 1.8.7 | 14 December 2026 | [What's new in 1.8.7](https://github.com/boseit-dev/boseit-builds/releases/tag/grand-apex-1.8.7) |
| 1.8.6 | 12 December 2026 | [What's new in 1.8.6](https://github.com/boseit-dev/boseit-builds/releases/tag/grand-apex-1.8.6) |
| 1.8.5 | 9 December 2026 | [What's new in 1.8.5](https://github.com/boseit-dev/boseit-builds/releases/tag/grand-apex-1.8.5) |
| 1.8.4 | 7 December 2026 | [What's new in 1.8.4](https://github.com/boseit-dev/boseit-builds/releases/tag/grand-apex-1.8.4) |
| 1.8.3 | 6 December 2026 | [What's new in 1.8.3](https://github.com/boseit-dev/boseit-builds/releases/tag/grand-apex-1.8.3) |
| 1.8.2 | 6 December 2026 | [What's new in 1.8.2](https://github.com/boseit-dev/boseit-builds/releases/tag/grand-apex-1.8.2) |
<!-- /sync -->

Every release, with full notes and checksums, is on the [releases page](https://github.com/boseit-dev/boseit-builds/releases?q=grand-apex).

## Security

Please report security problems privately, as described in the [security policy](https://github.com/boseit-dev/grand-apex-game/security/policy). Don't post them in a public issue.

---

Grand Apex © Boseit Studio. All rights reserved. Screenshots and clips are from the real game.
