# Jarvis for Mac, iPhone and iPad

These are native SwiftUI versions of the Jarvis screen watcher. They use the same agent as `../jarvis.py`: Jarvis screenshots your screen, skips frames that haven't changed, asks Claude whether what you're watching for is on screen, and sends you a notification when it is.

| | How it watches |
|---|---|
| **Mac** (macOS 14+) | A menu bar app plus a window. It captures the main display with ScreenCaptureKit and hides its own windows from the capture. |
| **iPhone / iPad** (iOS 17+) | iOS doesn't let apps capture the screen silently. Jarvis uses a **screen broadcast extension**: you tap Start Broadcast, and Jarvis watches your whole screen across all apps until you stop it. A red indicator shows while it runs. |

## Install on iPhone / iPad for free (no Mac, no $99)

GitHub builds the app for you. You install it with **SideStore**, a free sideloading app that signs it with your normal Apple ID.

**1. Download the app file.** Go to the repo's **Actions** tab, open the latest green **Jarvis apps** run, and download **Jarvis-iOS** (a zip containing `Jarvis.ipa`). Unzip it and save `Jarvis.ipa` to the Files app on your phone (via iCloud Drive, AirDrop, or by downloading it in Safari on the phone while signed in to GitHub).

**2. Set up SideStore (one time, needs a computer for ~15 min).** Follow the official guide at **sidestore.io**: it uses a Windows PC, Mac or Linux machine once to install SideStore and create a pairing file. After that, SideStore works on the phone by itself.

**3. Install Jarvis.** Open SideStore → **My Apps** → **+** → pick `Jarvis.ipa`. Sign in with your Apple ID when asked (SideStore talks to Apple directly).

**4. Turn on Developer Mode.** **Settings › Privacy & Security › Developer Mode** (the phone restarts). Then open Jarvis.

**Free Apple ID limits:**
- Apps last 7 days. SideStore refreshes them in the background, or you can tap **Refresh All** in SideStore.
- You can have 3 sideloaded apps at once. Jarvis counts as 2, the app plus its screen-watching extension.

Do the same on your iPad: the IPA works on both.

AltStore (altstore.io) works the same way if you prefer it, but it needs your computer on the same Wi-Fi each time it refreshes the app.

## Install with Xcode (if you have a Mac)

You need **Xcode 15 or later** and an Apple ID. A free account works for your own devices, but apps installed that way expire after 7 days and have to be run again from Xcode.

```bash
cd jarvis/apple
./setup.sh            # installs XcodeGen via Homebrew if needed, generates and opens Jarvis.xcodeproj
```

Then in Xcode:

1. **Signing.** Click the project, and for each of the 3 targets (`JarvisMac`, `JarvisiOS`, `JarvisBroadcast`) open *Signing & Capabilities* and choose your **Team**. If Xcode says a bundle ID is taken, rerun with your own prefix, for example `JARVIS_BUNDLE_PREFIX=com.yourname.jarvisapp ./setup.sh`.
2. **Mac app.** Pick the `JarvisMac` scheme and *My Mac*, then press ⌘R. The first time you start watching, macOS asks for **Screen Recording** permission. Allow it, then quit and reopen Jarvis.
3. **iPhone / iPad.** Plug in the device (or pair it over Wi-Fi), pick the `JarvisiOS` scheme and your device, then press ⌘R.
   - On the device, turn on **Settings › Privacy & Security › Developer Mode** (it restarts the device).
   - With a free account, also trust yourself under **Settings › General › VPN & Device Management**.
   - Run it once for the iPhone and once for the iPad.

## Use

1. Open Jarvis, then go to **Settings**. Enter what to watch for (for example "a new sweepstakes or giveaway email arrives") and your Anthropic API key. The key is stored in the device Keychain.
2. **Mac:** click **Start watching** (or use the 👁 menu bar icon).
   **iOS:** tap the round button, then **Start Broadcast**, then switch to whatever app you want watched.
3. Alerts arrive as notifications. The Recent list shows each observation.

## Things to know

- **Privacy:** every frame Jarvis sends goes to the Anthropic API. Stop it before you open banking, passwords or private messages.
- **Cost:** frames are only sent when the screen changes, at most once per interval (default 15s). To spend less, raise the interval or the change sensitivity.
- **iOS limits:** watching stops when the device locks, and iOS ends the broadcast if the extension goes over its ~50 MB memory limit. Jarvis downsizes frames to stay well under it.
- **App Groups:** the iPhone app and its broadcast extension share settings through an App Group. SideStore renames it for your Apple ID, and Jarvis picks up the new name automatically.
- **Model:** `claude-opus-5-5` at low effort, with the server-side refusal fallback turned on. Effort can be changed in Settings.

## Layout

```
project.yml            XcodeGen spec (3 targets)
Shared/                Claude client, settings/Keychain/log, the WatcherEngine agent
SharedUI/              Settings form + observation row (used by Mac and iOS)
Mac/                   Menu bar app + ScreenCaptureKit capture
iOS/                   iPhone/iPad app + broadcast picker
Broadcast/             ReplayKit broadcast extension that watches the screen
```
