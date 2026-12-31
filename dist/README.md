# JustProxy distribution artifacts

This directory contains the v0.3.0-beta.6 test release:

- `android/JustProxy-android-0.3.0-beta.6-debug.apk`: debug-signed Android 8.0+ sideload build with the one-peer WireGuard gateway, optional legacy proxy, and disabled-by-default Shizuku airplane-mode IP-rotation beta.
- `python/justproxy_client-0.3.0b6-py3-none-any.whl`: Python 3.9+ control API client wheel with `rotate_ip()`.
- `python/justproxy_client-0.3.0b6.tar.gz`: Python client source distribution, not the complete JustProxy repository source.
- `SHA256SUMS.txt`: matching SHA-256 digests for all three release artifacts.
- `RELEASE-NOTES.md`: the text of the GitHub release.

Beta.6 keeps the computer online during **Reconnect** (about 0.3 seconds instead of 15 in our test), handles many connections at once, exports a `.conf` that imports without renaming, and recovers better from a failed IP rotation. The Python client reports broken connections as SDK errors; its API is unchanged.

Tested on an Android 15 emulator: updating over beta.5, a fresh install, WireGuard and proxy transfers with checksums, losing and regaining mobile data, and real Shizuku airplane-mode cycles, including the app being killed during one. The real-Pixel checklist in the README has not been run for this build.

The airplane-mode rotation behavior introduced in beta.3 is retained. Beta.3 replaced data-only rotation behind **Rotate now**, scheduled rotation, and `POST /v1/ip-rotate` with an airplane-mode cycle. It waits for cellular detach, keeps the configured one-second default hold, always attempts to turn airplane mode off, verifies recovery, and safely migrates any beta.2 recovery marker.

The custom Windows desktop executable is no longer distributed. Install an official WireGuard client separately from [wireguard.com/install](https://www.wireguard.com/install/), then import the standard `.conf` exported by the Android app. The Python wheel remains the supported scriptable status/control interface.

These are pre-1.0 test builds. The APK is not a Play Store production build, so Android may display a sideloading or debug-signing warning. The files on the GitHub release page are the ones in this directory, and from beta.6 on they are always signed with the same debug key, so later versions update in place. The APKs on the release pages of beta.5 and earlier had a different key each time. If Android rejects the update, uninstall the old test build once; this clears JustProxy settings, analytics, credentials, its stored peer, and any pending Shizuku recovery marker. Turn mobile data on and export anything you need before uninstalling. Download artifacts only from the `justdataplease/justproxy` repository or its GitHub Releases page and verify their matching checksums before installing them.

Shizuku is not included in the APK. Install it only from an [official Shizuku download](https://shizuku.rikka.app/download/) and follow the [official setup guide](https://shizuku.rikka.app/guide/setup/). A current Shizuku API 13 server, cellular-only egress, and explicit permission are required. The feature uses a 1-second default airplane-mode hold after cellular disconnect (allowed 1-10 seconds) and a 1-1440-minute interval, and Shizuku must be started again after each non-root phone reboot. A carrier may return the same IP. If Android or Shizuku fails during recovery, turn airplane mode off manually.

Airplane mode interrupts cellular calls/texts and can interrupt Wi-Fi. Automatic rotation through a phone hotspot is unsupported because the hotspot may not restart automatically. For a Pixel on a shared trusted router, prepare Wi-Fi once: manually turn airplane mode on, turn Wi-Fi back on and reconnect, then turn airplane mode off. Pixel should remember that choice for later cycles.

On PowerShell, calculate the APK digest with:

```powershell
Get-FileHash .\android\JustProxy-android-0.3.0-beta.6-debug.apk -Algorithm SHA256
```

Compare the result with the `SHA256SUMS.txt` published in the same v0.3.0-beta.6 release. The exported WireGuard `.conf` is not a public distribution artifact: it contains a client private key and must be transferred and stored securely.

See the repository [README](../README.md) for official-client import steps, same-LAN/hotspot requirements, cellular fail-closed behavior, endpoint/firewall limitations, exact Shizuku setup and recovery limitations, separate `/v1/rotate` and `/v1/ip-rotate` actions, Python usage, and the real-Pixel smoke-test checklist.
