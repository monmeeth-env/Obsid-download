# Obsid privacy

Obsid has no accounts, no analytics and no tracking. It does not send anything to its developers.

## What stays on your PC

| Data | Where |
|---|---|
| Quick notes | `%APPDATA%\Winland\notes.json` |
| Clipboard history (text, links and file names you copy; turn it off any time in the Clipboard panel) | `%APPDATA%\Winland\clipboard.json`. Copied pictures are kept in memory only and are gone when Obsid closes. |
| Reminders (Obsid Pro) | `%APPDATA%\Winland\reminders.json` |
| Settings | `%APPDATA%\Winland\settings.json` |
| Obsid Pro license key (if you add one) | Inside `settings.json`. It's checked on your PC; Obsid never sends it anywhere. |
| Anthropic API key (if you add one) | Inside `settings.json`, encrypted with Windows DPAPI so only your Windows account can read it |

Delete the `%APPDATA%\Winland` folder to remove all of it. In the Microsoft Store version (Obsid), Windows keeps these files in the app's own folder and removes them when you uninstall it.

## What Obsid reads

- **Now playing:** the song title, artist, album art and playback position that apps report to Windows' media controls. Obsid only displays this; it does not store or send it anywhere.
- **Your Start menu app list:** to find AI apps you have installed. Nothing leaves your PC.
- **Touchpad finger positions (Obsid Pro, only while trackpad gestures are on):** used on the spot to recognise the volume and brightness gestures. They are never stored or sent anywhere.
- **Key presses (Obsid Pro, only while keyboard sounds are on):** Obsid notices each key going down and up so it can play a click. It only checks whether it's an ordinary key, a wide key (Enter, Backspace, Shift…) or the space bar, then forgets it. What you type is never recorded, stored or sent anywhere.
- **Which window is in front:** only to check whether it's full-screen, so the island can hide.
- **What you copy (while clipboard history is on):** saved on your PC so you can paste it again. Items that password managers mark as private are skipped, and nothing you copy is ever sent anywhere.
- **Speaker volume, microphone mute, screen brightness, Wi-Fi and Bluetooth (Quick controls):** read and changed only when you use those controls.

## What leaves your PC

- **Buying Obsid Pro in the Microsoft Store version:** the purchase is handled entirely by Microsoft under [Microsoft's privacy statement](https://privacy.microsoft.com/privacystatement). Obsid only asks Windows whether Pro is owned; it never sees your payment details.
- **Built-in Claude chat:** only if you use it, your messages are sent to Anthropic's API using your own API key, under [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy).
- **AI apps and websites** you open from the island are separate apps with their own privacy policies. Obsid just opens them.

## Questions

Email winland.app@gmail.com, or open an issue at https://github.com/monmeeth-env/Obsid-download/issues.
