# Direct mode fixes for macOS

This fork fixes Direct mode voice calls in Discord Drover for macOS.
It is based on upstream [v0.1.13](https://github.com/hosxam/discord-drover-macos/tree/v0.1.13)
(commit `3dd427be3f0ceeec1d7a15eab99b29dfa010ffde`).

## Tested setup

| Item    | Version                    |
| ------- | -------------------------- |
| Mac     | Apple M1                   |
| macOS   | 26.5.1                     |
| Discord | Stable 0.0.425             |
| Mode    | Direct                     |

Result: a live voice call connected (`RTC_CONNECTING => CONNECTED` in the
Discord log), and the Drover dylib was loaded in the running Discord process.
The Swift release build and the upstream UDP, HTTP and SOCKS5 shim tests
passed. Other Discord builds and macOS versions have not been tested.

## What was broken and what changed

### 1. Crash when joining a call

macOS attributed camera access to the Drover launcher. The launcher had no
privacy usage descriptions, so macOS terminated the Discord renderer.

**Fix:** `App/Info.plist` now includes `NSCameraUsageDescription` and
`NSMicrophoneUsageDescription`. Input Monitoring can stay denied.

### 2. "No Route" in voice calls

Drover injected its library into Discord's lightweight launcher app. The real
Discord runtime started without the library, so the shim never ran.

**Fix:** `DroverController.swift` now detects the launcher (it has
`Contents/Resources/launcher.conf`), works out the channel (stable, PTB or
Canary) and version, finds the installed runtime under
`~/Library/Application Support/<channel>/app-<version>/`, copies that runtime
into Drover's managed folder and launches the copy with the shim. If the
runtime is not installed yet, Drover asks you to open Discord normally once,
quit it and retry.

### 3. Renderer crash at startup (Krisp)

The crash stack went through CoreFoundation from Discord's optional Krisp
noise suppression module. This fork does **not** change Krisp
automatically. The manual workaround is below. Krisp noise suppression is
unavailable while it is applied.

## Build

```sh
git clone https://github.com/mazen320/macos-drover.git
cd macos-drover
bash Scripts/build-app.sh
```

This creates `build/Discord Drover.app`. Local builds are ad-hoc signed.

## Krisp workaround (optional)

Only do this if Discord's renderer still crashes at startup. Quit Discord
first. Replace `0.0.425` with your installed Discord version.

Disable Krisp:

```sh
modules="$HOME/Library/Application Support/discord/app-0.0.425/modules"
if [ -d "$modules/discord_krisp-1" ] && [ ! -e "$modules/.drover-disabled-discord_krisp-1" ]; then
  mv "$modules/discord_krisp-1" "$modules/.drover-disabled-discord_krisp-1"
fi
```

Then start Discord from Drover in Direct mode and try a call.

Restore Krisp (quit Discord first):

```sh
modules="$HOME/Library/Application Support/discord/app-0.0.425/modules"
if [ -d "$modules/.drover-disabled-discord_krisp-1" ] && [ ! -e "$modules/discord_krisp-1" ]; then
  mv "$modules/.drover-disabled-discord_krisp-1" "$modules/discord_krisp-1"
fi
```

If Discord has already reinstalled a fresh copy of Krisp, keep both folders
until you decide which one to keep.

Discord updates can change the runtime layout or reinstall Krisp. Test with a
fresh live call after each update.

## Patch only

To apply these fixes to your own upstream checkout instead of using this fork:

```sh
git clone https://github.com/hosxam/discord-drover-macos.git
cd discord-drover-macos
git switch -c direct-mode-macos-fix v0.1.13
git apply --check /path/to/direct-mode.patch
git apply /path/to/direct-mode.patch
```

`direct-mode.patch` is in this repo's root.
