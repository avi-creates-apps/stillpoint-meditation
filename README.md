# Stillpoint

A personal, phone-first meditation practice PWA. It provides an editable session sequence, stage timer, optional spoken cues via the device's system voice, transition bells, a low-volume original ambient music pad with an adjustable mix, reflections, daily/weekly/monthly tracking, and JSON export. Practice records and notes are stored locally in the browser on the device.

## Run on iPhone

A Home Screen app requires HTTPS hosting. Upload the contents of this folder to any HTTPS static host, open its URL in Safari on iPhone, then tap **Share → Add to Home Screen**. Open it once while online; the service worker caches the app for later offline use. On first launch, allow audio/speech when prompted. Safari should remain open during a session because iOS may suspend browser timers when the device locks. The spoken cues use iOS text-to-speech; the available voice depends on the phone's installed system voices.

This package is a web app, not a signed `.ipa`. A native iOS app requires an Apple developer signing/build workflow.

## Notes

- This is a general concentration practice and does not teach, reproduce, or claim to be the YSS/SRF Hong-Sau or Aum techniques.
- Data stays in this browser's local storage. Use **Download backup** to save an export before clearing browser data or changing devices.
- A meditation stopped early is logged as a partial sit. Completing a session records the full elapsed duration.
