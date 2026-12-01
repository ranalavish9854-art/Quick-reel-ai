# ClipMaster AI 2.0 — iPhone web app

## Version 2.0 features
- Optional local speech-to-text using Whisper Tiny through Transformers.js in the browser.
- Ranks timestamped speech chunks using hook/emotion/emphasis/question phrase heuristics.
- Falls back to local audio-energy peak suggestions when timestamped speech chunks are unavailable.
- Accepts a pasted timestamped transcript as a fallback.
- Preview suggestions and export vertical, square or original framing with an optional title overlay.
- No paid API, account, or upload to a ClipMaster server.

## Free model details
The app loads `Xenova/whisper-tiny.en` via Transformers.js from jsDelivr/Hugging Face. Model files are downloaded by the browser and inference runs locally. This requires internet on first use and device memory. The app does not call a paid inference API. This does not mean the model download or CDN is hosted by this project.

## iPhone setup (free)
1. Create a public GitHub repository named `clipmaster-ai`.
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to its root (replace the previous version).
3. In Settings → Pages, deploy from branch `main`, folder `/root`.
4. Open the published HTTPS URL in Safari.
5. Tap Share → Add to Home Screen.
6. Keep an internet connection for first-time model download. Later model files may be browser-cached, but cache eviction is controlled by iOS.

## Use
1. Select a local video in Photos or Files.
2. Choose clip duration and number of suggestions.
3. Tap Detect viral moments with AI.
4. Wait for the Whisper model to load and transcribe; this can take several minutes.
5. Review and preview ranked clips.
6. Choose 9:16 and 720p, optionally add a fixed title, and export.
7. Find downloads in Files → Downloads.

## Known limitations
- iOS Safari's memory limits may prevent Whisper Tiny from loading or running on long media. Try a short video (1–3 minutes) and keep Safari foregrounded.
- Whisper Tiny transcription is not a guarantee of perfect words, especially for game audio, overlapping speakers, slang, music, or non-English speech.
- Viral scores are heuristics, not a prediction of views or virality.
- The optional caption is a fixed title overlay, not word-by-word subtitles.
- MediaRecorder export and MP4/WebM support vary by iOS version. If export fails, try 720p, fewer clips, and a shorter source video.
- Use only media you own or have permission to publish.
