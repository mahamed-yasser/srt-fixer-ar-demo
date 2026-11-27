# SRT Fixer AR demo (مُصلح الترجمة العربية)

Live demo of an offline Arabic SRT/VTT subtitle fixer. Everything runs in your browser; no file is uploaded and the page makes no network requests.

- Every fix is opt-in and shown in a before/after preview. The original file can be downloaded unchanged.
- Fixes: encoding (windows-1256 guess flagged, mojibake repair), Arabic punctuation next to Arabic letters, optional RTL marks, timing shift/fps/overlap trimming, SRT <-> VTT.
- If the output would lose something (for example WEBVTT notes when writing SRT), the page lists it in Arabic and asks you to acknowledge before downloading.

Limits: tested in Chrome only; no ASS/SSA; no real-player (VLC/TV) rendering test; the encoding choice is a guess you should check in the preview. Sample data is synthetic.

MIT licensed. Made by Mahamed Yasser.
