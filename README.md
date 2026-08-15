# Arco 2.0 for macOS

Arco is a local-first personal violin practice companion for developing players through approximately Grade 8.

This public repository contains **compiled macOS release artifacts only**. It does not publish the app's source code, Xcode project, debug symbols, or development assets.

## Download

Download `Arco-2.0.0-macOS.zip` from the [latest release](https://github.com/theisegoria/Arco/releases/latest), unzip it, and move `Arco.app` to Applications.

Arco 2.0 requires macOS 26 or later and includes native Apple silicon and Intel code.

The public build is ad-hoc signed and is not Apple-notarized. On first launch, Control-click `Arco.app`, choose **Open**, then confirm **Open**. macOS may otherwise block a normal double-click.

## Highlights

- Today-first practice planning with a deterministic, explainable routine coach
- Repertoire, routines, session blocks, reflections, and practice history
- Live violin pitch feedback with fingerboard guidance, double stops, harmonics, and vibrato awareness
- Stable tuner with target tones, calibration, tuning trace, and compact stand mode
- Pitch games, Pitch Match, procedural sight reading, and grade-aware scale practice
- PDF and MusicXML score import, score viewing, annotations, and passage-linked practice
- Explicit take recording with waveform preview, notes, summaries, export, and deletion
- Progress views for duration, consistency, intonation, rhythm, strings, repertoire, routines, and scales
- Native macOS 26 Liquid Glass interface with keyboard navigation, accessibility support, and restored window state

## Standalone build notes

The ad-hoc public build runs locally without an account or network connection. Private iCloud sync is unavailable in this standalone distribution because Apple CloudKit entitlements require an Apple Developer signature. The app detects that condition and keeps iCloud controls disabled; local practice, scores, history, and recordings remain available.

Like all distributed native applications, the compiled binary can still be inspected or reverse-engineered. This repository omits source and developer metadata but does not claim to make the executable opaque.

## Privacy

Arco is designed around local practice:

- Microphone access is requested only when entering an audio feature.
- Live pitch analysis does not require recording and raw pitch frames are not retained.
- Audio is saved only after an explicit **Record Take** action.
- The app does not listen in the background; microphone analysis pauses when Arco is backgrounded.
- No advertising or third-party analytics are included.
- This standalone build does not upload practice data, scores, or recordings.
- Users can export or delete their local data from within the app.

Questions about privacy can be sent to [bhaire@icloud.com](mailto:bhaire@icloud.com).

Copyright © 2026 Benjamin Haire. All rights reserved.
