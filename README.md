# Muslim Daily – Dhikr Counter

A simple, offline-friendly web app for counting dhikr. Say the phrase aloud and the counter goes up, or just tap.

## Features
- **Voice counting** – tap "Start listening" and say *SubhanAllah*, *Alhamdulillah*, *Allahu Akbar*, *La ilaha illallah* or *Astaghfirullah*. Each recognised phrase adds one.
- **Tap counting** – tap the dial as a fallback.
- **Targets** – choose a goal (e.g. 33); the dial fills and the phone vibrates when you reach it.
- **Persistent** – counts, target and language are saved in the browser (`localStorage`).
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

## Troubleshooting
- **Nothing counts:** allow microphone access, check the "Heard:" line, and switch the speech language.
- **"Microphone blocked":** enable mic and speech-recognition permissions for the site in browser or system settings.
