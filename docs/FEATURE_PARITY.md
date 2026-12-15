# Lyra Feature Parity Matrix

- Version: 1.0
- Research checked: 2026-12-15
- Reference: Lyra: Church Musician Tools public App Store description and public version 1.1 notes.
- Important: this records advertised capabilities, not independent hands-on verification.

## 1. Publicly described capabilities

| Lyra capability | Public description | MD Worship target | Priority |
|---|---|---|---|
| SongMap from audio | Import audio; build sections, bars/beats, chords, lyrics, key, tempo, meter on-device | Audio import and candidate map generation with review/edit | P1 / Spike |
| Chord detection | Chords detected from song audio | Candidate chord timeline with confidence and manual correction | P1 / Spike |
| Section detection | Sections detected from audio | Candidate section labeling | P1 / Spike |
| Bars and beats | Chords placed on beat grid | Editable bar/beat timeline | P0/P1 |
| Lyrics detection | Lyrics placed under chart | Paste/import first; optional transcription | P1 / Spike |
| Chord editing | Tap beat or drag chord to another beat | Touch-friendly grid editor | P0/P1 |
| Key/tempo/meter | Change key, tempo, time signature; transpose | Preserve source values and allow arrangement overrides | P0 |
| Chord display | Letter chords or numbers (1, 6m, 4) | Letter and Nashville number modes | P1 |
| AI chord suggestions | Substitute and passing chords with preview over vocal | Reviewable suggestions and A/B preview | P2 / Spike |
| Live Detection | Play part after count-in/metronome; chords written to grid | Instrument-input capture and candidate chord entry | P2 / Spike |
| Change Genre | Re-voice song for another band feel; save genre version | Alternate arrangement and preview workflow | P2 / Spike |
| Instrument participation | Choose instruments playing in each section | Per-section participation and cues | P0 |
| Follow-along practice | Song map follows playback beat-by-beat | Timeline synchronized to reference playback | P1 |
| Stem mixer | Control vocals, keys, guitar, bass, drums | Multitrack/stem mixer with custom tracks | P1 |
| Metronome | Built-in metronome | Configurable metronome and count-in | P0 |
| Follow Your Instrument | Map moves with musician as they play | Instrument-follow mode; method to be validated | P2 / Spike |
| Playlist sharing | Share playlist through iCloud link | Secure link/QR, cloud and LAN sharing | P0 |
| Join as musician | Join link, choose role, see instrument part | Invitation, team membership, role/instrument selection | P0 |
| Shared notes | Whole band, role, or instrument notes | Scope-aware annotations | P0/P1 |
| Voice notes | Record notes for team/role/instrument | Voice annotations with access controls | P1 |
| Personal notes | Private member notes | Private annotations | P0/P1 |
| Updated map distribution | Save change and band gets updated map | Versioned sync with offline recovery | P0 |
| Local/iCloud storage | Songs, maps, notes stay on iPhone and iCloud | Local-first storage plus optional cloud sync | P0 |

## 2. Public version 1.1 notes also mention

- Redesigned key, tempo, and time-signature editors.
- Genre variants saved as separate versions.
- Dragging chords to another beat.
- Pasting full lyrics and placing them on bars.
- Instrument participation per section.
- Stem levels shown as percentages.
- Spoken sound cue calling each section before it starts.
- Follow instrument while playing.
- Controls step aside during playback; previous/next song controls.
- Share playlist through system share sheet.
- Musicians can save playlist songs to their own library.
- Rename songs.
- Section notes shown above section names.
- Optional downloads for Lyrics Detection and Section Labeling.
- Faster analysis and reduced storage.

These details belong in the parity backlog, but are not all MVP blockers.

## 3. Improvements beyond parity (proposed, not Lyra claims)

| Improvement | Description | Priority |
|---|---|---|
| True local Wi-Fi sessions | Rehearsal and cue control without internet | P0 |
| MD live console | Current song/section, cue history, next/previous, repeat, stop | P0 |
| State recovery | Sequence IDs, acknowledgements, replay/snapshot after reconnect | P0 |
| Service context | Date, team assignments, notes, transitions, templates | P1 |
| Explicit permissions | MD approves arrangement; private notes remain private | P0 |
| Per-setlist overrides | Change one service without mutating master song | P0 |
| Export/backup | Portable song-map and setlist export | P1 |
| Tablet/landscape UI | Dedicated MD dashboard and chart view | P1 |
| Accessibility/live readability | Large type, high contrast, low distraction | P0 |
| Audit/history | Who changed what and when | P1 |
| MIDI/foot pedals | Hardware control integrations | P2 |
| Service planner | Scheduling and availability | P2 |

## 4. Verification caveats

- Baseline is derived from public App Store description and version 1.1 release notes.
- Lyra says audio analysis runs on-device and songs/maps/notes stay on iPhone and iCloud; MD Worship does not assume the same internal architecture.
- Exact algorithms, supported audio formats, model details, sync guarantees, and edge-case behavior are not publicly specified.
- Feature parity means equivalent user-visible capability, not identical implementation.
- A feature may be marked Implemented only after its acceptance test exists and passes.

## 5. Reference

- [Lyra: Church Musician Tools — App Store](https://apps.apple.com/sg/app/lyra-church-musician-tools/id6825233520)
