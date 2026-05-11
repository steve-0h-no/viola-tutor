# Viola Tutor App

## Purpose
A browser-based tool to help Steven's son (playing ~1 year) learn viola.
Shows sheet music, plays it back audibly, and displays the viola fingerboard
with finger placement for each note in real time.

---

## Current State — V2 (complete, working)

**V2 Features Added:**
- **Instrument Selection**: Support for both viola and violin with correct open strings (C-G-D-A for viola, G-D-A-E for violin)
- **Loop Practice**: Click-to-set loop start/end directly on rendered sheet music for focused practice
- **Metronome Click Track**: Audible metronome with quarter/eighth/sixteenth note divisions
- **Visual Beat Indicator**: Flashing circle that syncs with metronome (blue for regular beats, orange for downbeats)
- **Proper Note Durations**: All note types (half, quarter, eighth, sixteenth, dotted, etc.) play for correct durations
- **Tempo Control**: BPM slider always represents quarter notes per minute, click division only affects click frequency
- **Unified Timing System**: Tick-based playback ensures perfect sync between notes, metronome, and visual indicators

Single self-contained file: `index.html`
No build step, no dependencies, no server needed — just open in a browser.
Requires an internet connection to load OSMD from CDN (jsDelivr).

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Sheet music rendering | [OpenSheetMusicDisplay (OSMD) 1.8.2](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay) via CDN | Full MusicXML support, built-in cursor, free |
| Audio synthesis | Web Audio API (no library) | No dependency, works in any browser |
| Fingerboard | Inline SVG drawn dynamically by JS | Full control over layout and animation |
| Framework | Vanilla JS | No build tooling, keep it simple |

---

## Architecture (all in index.html)

### Layout (top to bottom, flex column, 100vh)
1. **Header** — app title + status pill ("Polar Papa's Chanda Concerto")
2. **Controls bar** — file open, demo button, instrument selector, loop controls, play/pause/stop, tempo slider, click track controls, position pref, string pref
3. **Sheet music area** — OSMD renders here; white background; scrollable; cursor follows playback
4. **Note info bar** — current note name, string, finger number badge, position, fingering note
5. **Fingerboard SVG** — visual instrument neck with real-time finger dot

### Key JS Modules (all inline)

#### Fingering Engine — `getFingering(midiNote, preferPos, preferStr, prevFingering)`
- Covers positions 1–4
- Position base semitones: pos1=+2, pos2=+4, pos3=+5, pos4=+7 above open string
- Finger mapping from 1st finger: 0st=1, 1st=2(low), 2st=2, 3st=3(low), 4st=3, 5st=4, 6st=4(ext)
- Scoring: lower position preferred; bonus for staying on same string / same position as prev note
- Falls back recursively if preferred string has no valid fingering
- Open strings preferred over fretted equivalents

#### Fingerboard Drawing — `drawFingerboard(fingering)`
- SVG viewBox 0 0 760 150; nut at x=80, end at x=738
- Strings at y: A=35, D=62, G=89, C=116 (high to low, top to bottom)
- X position uses equal temperament formula: `(1 - 2^(-st/12)) / (1 - 2^(-18/12))`
  spans 18 semitones (~5th position reach)
- Always draws dashed position reference lines at 1st/2nd/3rd/4th position markers
- Active note: glowing dot (string color) with finger number; "O" for open string
- Active position region: semi-transparent band across all strings
- Hand frame reference: vertical colored bar at the 1st-finger anchor of the active position
- String highlight: colored line from nut to finger position

#### Audio Engine — `initAudio()` / `playViola(midiNote, durSecs)`
- `initAudio()` is async — must be awaited before first note (AudioContext.resume() is async)
- Synthesis: two detuned sawtooth oscillators (freq * 1.0025 for richness)
- Vibrato: LFO oscillator at 5.8 Hz, gain = freq * 0.009
- Low-pass filter: cutoff = min(freq * 5.5, 4000 Hz), Q=0.6 (dark viola tone)
- ADSR: attack=70ms, decay=120ms, sustain=0.20, release=180ms
- Master gain = 0.65; note duration = durSecs * 0.88

#### OSMD Integration — `loadXML()` / `playStep()` / `getNotesFromCursor()`
- **Always recreate OSMD instance** on each file load (clear innerHTML first, then `new OSMD(...)`)
  — reusing the instance after clearing innerHTML causes stale SVG references
- **Robust note extraction** (`getNotesFromCursor`) tries three paths in order:
  1. `cursor.NotesUnderCursor()` — primary
  2. `cursor.VoicesUnderCursor()` → `.Notes` — fallback
  3. `cursor.Iterator.CurrentVoiceEntries` → `.Notes` — last resort
- **MIDI conversion**: OSMD `pitch.halfTone` + 12 = MIDI note number
  (OSMD C4=48, MIDI C4=60). Handles both `halfTone` and `HalfTone` casing.
- Playback loop: read note → update display → play audio → `cursor.next()` → setTimeout
- Duration: `note.Length.RealValue` (decimal quarter notes) × (60000 / BPM) ms
- End detection: `cursor.Iterator.EndReached`

#### File Loading
- `.xml` / `.musicxml` → `FileReader.readAsText()` → pass string to `osmd.load()`
- `.mxl` (compressed) → `FileReader.readAsArrayBuffer()` → `new Uint8Array(buf)` → `osmd.load()`

---

## Controls & Keyboard Shortcuts

| Control | Function |
|---|---|
| 📂 Open MusicXML | Load .xml / .musicxml / .mxl from disk |
| 🎵 Demo Song | Loads built-in Twinkle Twinkle (D major, alto clef) |
| ▶ / ⏸ | Play / Pause |
| ⏹ | Stop and reset to beginning |
| Tempo slider | 20–200 BPM |
| Position pref | Auto / force 1st–4th position |
| String pref | Auto / force a specific string |
| `Space` | Play / Pause |
| `→` | Step one note forward (pauses if playing) |
| `Esc` | Stop |

---

## String Colors (consistent throughout UI and SVG)

| String | Color |
|---|---|
| A | `#e5c07b` (gold) |
| D | `#98c379` (green) |
| G | `#61afef` (blue) |
| C | `#e06c75` (red) |

---

## Demo Content
Built-in MusicXML: **Twinkle Twinkle Little Star in D major**, 12 measures, alto clef,
written for viola first position. Embedded as a template literal in JS — no file needed.

---

## Known Limitations (V1)
- No repeat sign handling — playback goes straight through without repeats
- Chords: only the first pitched note is used for fingering (melody voice)
- No bow direction (down-bow / up-bow) detection or display
- No measure-loop feature
- No offline mode — OSMD loads from CDN (jsDelivr), requires internet
- Fingering is algorithmic (scored candidates), not hand-verified for every piece

---

## V2 Ideas (discussed in session)
- **Measure loop** — repeat a selected measure at reduced tempo until clean
- **Bow direction** — parse down-bow / up-bow markings from MusicXML and display
- **Open string visual distinction** — different dot style vs fingered notes
- **Scale / exercise library** — built-in fingering exercises per position (good for 2nd/3rd position work)
- **Note duration glow** — dot stays lit proportional to note length
- **Offline mode** — bundle OSMD inline so it works without internet
- **Click-to-jump** — click a note in the score to jump cursor there
- **Metronome click track** — audible click in addition to note playback

---

## File Locations
- App: `~/Workspace/apps/viola-tutor/index.html`
- Original build location (session artifact): `~/viola-tutor/index.html` (same file, different path)

---

## How to Run
1. Open Finder → `~/Workspace/apps/viola-tutor/`
2. Double-click `index.html` — opens in default browser
3. Or: press ⌘+Shift+G in Finder, type `~/Workspace/apps/viola-tutor`

For easy daily access: drag `index.html` to the Dock or Desktop.

## MusicXML Sources
- [musescore.com](https://musescore.com) — free account, search any piece, download as MusicXML
- IMSLP — some public domain scores have MusicXML
- MuseScore desktop app — export any score as MusicXML
