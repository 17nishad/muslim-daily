# Muslim Daily – Dhikr Counter

A simple, offline-friendly web app for counting dhikr. Say the phrase aloud and the counter goes up, or just tap.

## Features
- **Voice counting** – tap "Start listening" and say *SubhanAllah*, *SubhanAllahi wa bihamdihi*, *Alhamdulillah*, *Allahu Akbar*, *La ilaha illallah*, *La hawla wa la quwwata illa billah*, *La ilaha illallah wahdahu la sharika lah…* or *Astaghfirullah*. Each recognised phrase adds one. The long *La ilaha illallah wahdahu…* dhikr counts only once the whole phrase is heard, up to *…kulli shay'in qadir*.
- **Dhikr groups** – a group is an ordered routine where each dhikr has its own count. The app comes with **Night**: SubhanAllah ×33, Alhamdulillah ×33, Allahu Akbar ×34. Open the dhikr picker, choose a group and tap **Start**: it begins at the first dhikr, counts to its target, then moves on to the next automatically (a short chime and vibration mark each step) and stops, with the full chime, at the end of the group. Tap the dial to count by hand, or say the dhikr. Each step's progress is shown under the dial.
- **Edit groups** – tap **Edit** on a group (or **+ New group**) to rename it, change any dhikr's count, add or remove dhikr and reorder them with the ↑ ↓ buttons. Groups and an in-progress run are saved in the browser.
- **Tap counting** – tap the dial as a fallback.
- **Targets** – choose a goal (e.g. 33). When you reach it, counting stops, listening switches off, a chime plays and the phone vibrates. Tap Reset to start again.
- **Themes** – tap the palette button (top right) to choose **Gold** (black & gold) or **Emerald** (green & cream).
- **Light / dark mode** – follows your device's system setting by default and updates live when it changes. You can force Light or Dark from the same menu.
- **Screen stays awake while listening** – uses the Screen Wake Lock API (Android Chrome, Safari 16.4+). Browsers stop the microphone when the screen locks or you switch apps, so if that happens the app stops cleanly and shows "Listening paused… Tap Start listening to resume" when you return.
- **Persistent** – counts, target, language, theme and mode are saved in the browser (`localStorage`).
- **Speech language** – switch between Arabic and English recognition. If a phrase isn't picked up, try the other one.
- **Live "Heard:" line** – shows what the recogniser heard, to help debug.

## Usage
It's a static page (`index.html` + `manifest.webmanifest`). Serve it over **HTTPS** or `localhost`; browsers block the microphone on `file://` and plain HTTP.

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Browser support
Voice counting uses the Web Speech API (`SpeechRecognition`):
- Chrome / Edge (Android and desktop): supported.
- Safari 14.5+ on iOS/macOS: supported; needs Siri & Dictation on, and microphone and speech-recognition permission.
- Firefox: not supported. Tap counting still works.

Recognition is handled by the browser's speech service and generally needs an internet connection.

## Notes on the completion alert
- The chime is generated in the browser, so it needs no audio file. Browsers only allow sound after a tap, so it's enabled when you tap the dial or "Start listening".
- Vibration uses the Vibration API: it works on Android (Chrome/Edge) but **iOS Safari doesn't support it**, so iPhone users get the chime only. Check the phone isn't on silent.

## Troubleshooting
- **Nothing counts:** allow microphone access, check the "Heard:" line, and switch the speech language.
- **"Microphone blocked":** enable mic and speech-recognition permissions for the site in browser or system settings.
