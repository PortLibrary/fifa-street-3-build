# FIFA Street 3 for iPhone and iPad · Build your own IPA

Build **FIFA Street 3** (Xbox 360, 2008) as a native iOS app from your own disc. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#FStreet3iOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [FIFA Street 3 on PortLibrary](https://portlibrary.com/port/fifa-street-3-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/FStreet3iOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with FIFA Street 3 already selected. The game files have to come from a disc you own.

## What you need

- A free GitHub account
- Your Xbox 360 disc of FIFA Street 3 as a full, unpacked ISO image
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool

| Field | Value |
| --- | --- |
| Release | USA (English, French, German, Spanish, Italian) |
| Media ID | `7E7B76ED` |
| Version | 0.0.0.1 |
| Needed for the build | `default.xex` |

Other revisions are refused, because the guide checks the file's SHA-256.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `FStreet3iOS`. This imports the port and creates a draft release.
3. **Get `default.xex`.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#FStreet3iOS), tap **Choose ISO from Files** and pick your disc image. The page reads the image on your device and does not upload it. Keep the file name.
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach `default.xex` in the **Attach binaries** box, then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took a little over a minute. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Sign the IPA and install it.
2. Copy your disc image into the app's Documents folder and name it exactly `FIFA Street 3.iso`.
3. Open the app and choose **Play Now** for a match.

Use a gamepad or the touch controls. Tap **Layout** to move the buttons. In a match, A passes, X lobs, B shoots and RT sprints.

## Status

These are the results ibuhs reports for the port. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| iPhone Duo | About 3.5 minutes of a match played, 58.2 FPS on average. The title screen runs at 60 FPS |
| Mac test build | About a minute and a half of a Brazil against England match |
| Menus | Profile creation, team select, line-ups and match settings work |
| Full match | Not confirmed to the final whistle |
| Other modes | FIFA Street Challenge, Head to Head, Playground Picks, Practice Mode and My FIFA Street have not been tried |
| Xbox LIVE | Not available |
| Touch controls | A generic layout that has not been tuned for this game |

New shaders compile in the background while you play, so an effect can briefly be missing the first time it appears. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| "Missing default.xex" in the guide | Choose the full ISO of this game, not an extracted folder or another game |
| "Different game revision" | Compare the media ID of your disc with the table above |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The build stops at the file check | Attach `default.xex` to the `game-input` release with its original name, then run the build again |

## Keep game files private

`default.xex` and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. FIFA Street 3 and all related names belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
