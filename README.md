# LiveUpLife MVP 0.7

Mobile-first prototype for real-life development with RPG progression.

## What's new in 0.7
- XP is calculated from a single source of truth: starting balance + new recorded events.
- Level progress updates from XP (100 XP per level).
- Action confirmation before recording to reduce accidental taps.
- History supports deleting individual new test events and recalculates XP/stats.
- 7/30/90-day analytics.
- Rule-based quest and character-class recommendations with explanations.
- Attempts a one-time migration from localStorage key `livelup06`.

## Publish on GitHub Pages
Upload `index.html`, `manifest.webmanifest`, and `README.md` to the repository root, replacing existing files. Keep GitHub Pages set to the main branch and `/ (root)`.

## Important limitations
This is a front-end prototype. Data is stored locally in the current browser/device and does not sync across devices. The recommendations are rule-based, not a connected external AI model. No API key is included.
