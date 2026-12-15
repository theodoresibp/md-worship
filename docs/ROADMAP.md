# Product Roadmap and Sprint Plan

- Version: 1.0
- Status: Proposed sequencing; sprint duration depends on available capacity.
- Principle: deliver a working vertical slice, not broad placeholder screens.

## Phase 0 — Discovery and technical proof
Deliver:
- Confirm public Lyra baseline.
- Android project skeleton and CI build.
- SongMap canonical model spike.
- Room persistence spike.
- Two-device LAN WebSocket prototype.
- Audio playback and metronome spike.
- Supabase Auth/RLS/storage spike for optional cloud.
Exit: decisions recorded in ADRs; risks measured; no architecture blocker for first vertical slice.

## Phase 1 — Core offline product
- Navigation and design system.
- Personal/team song library.
- Song CRUD and search.
- Sections, lyrics, chords, key/BPM/meter.
- Transposition and chart renderer.
- Basic SongMap editor and undo/redo.
- Local persistence and export foundation.
Exit: create/edit/close/reopen/export without data loss; transposition tests cover all 12 pitch classes and supported chord qualities.

## Phase 2 — Arrangement and setlists
- Instrument catalog and role mapping.
- Per-section participation and scoped instructions.
- Arrangement versions.
- Setlist CRUD, reorder, event-specific overrides.
- Templates and shareable local export.
Exit: event override does not mutate master song; musician identifies their instrument part.

## Phase 3 — Team and LAN collaboration
- Team membership and invitations.
- QR/session-code join.
- LAN discovery and MD host/client.
- Realtime cues and state snapshots.
- Connection indicators and reconnect.
- Shared/private notes.
Exit: three physical Android devices complete controlled rehearsal without internet; reconnect and sequence-gap tests pass.

## Phase 4 — Practice and audio
- Metronome and count-in.
- Reference playback and chart timeline.
- Section loop and transport controls.
- Stem import and mixer.
- Spoken sound cue.
- Voice notes.
Exit: playback, route changes, audio focus, lifecycle behavior, and stem alignment pass device tests.

## Phase 5 — Cloud sync and remote collaboration
- Authentication.
- Cloud team/library schema and RLS.
- Outbox/inbox synchronization.
- Conflict detection/resolution.
- Object storage for user-owned assets.
- Remote invite/share.
Exit: offline edits sync safely; stale/concurrent writes do not silently overwrite.

## Phase 6 — Advanced music intelligence
- Audio import analysis.
- Chord, tempo, meter, section, lyric candidate detection.
- Chord suggestions.
- Live Detection.
- Change Genre.
- Follow Your Instrument.
Exit: benchmark data and accuracy thresholds agreed; confidence/uncertainty shown; results editable/rejectable; runtime, storage, battery, privacy, licensing documented.

## Phase 7 — Production readiness
- Tablet and landscape optimization.
- Accessibility.
- Crash/ANR and performance monitoring.
- Backup/restore and export.
- MIDI/foot pedal/page-turner feasibility.
- Service planner enhancements.
- Beta feedback and release hardening.

## Sprint breakdown

| Sprint | Scope | Demonstrable outcome |
|---|---|---|
| S0 | Requirements, ADRs, CI, project skeleton | Clean Android build and documented decisions |
| S1 | Domain models, Room, library UI | Create/search/edit locally stored songs |
| S2 | SongMap renderer and chord model | Readable chord/lyric map |
| S3 | Editor, transpose, undo/redo | Correctly edit and transpose songs |
| S4 | Arrangement and instrument views | Per-section instrument participation |
| S5 | Setlists and event overrides | Build and display service setlist |
| S6 | LAN join and host session | Two devices join one local session |
| S7 | Live cues and recovery | MD cue reaches musician and state recovers |
| S8 | Metronome and practice playback | Rehearse with count-in and section loop |
| S9 | Stem mixer and voice notes | Play stems and share scoped notes |
| S10 | Cloud sync | Optional remote backup and conflict workflow |
| S11+ | AI/audio intelligence and integrations | Validated advanced capabilities |

## Priority tiers

P0 first usable release: local library/SongMap, transposition, basic arrangement, setlist, team join, offline charts, LAN live cues, metronome, readable live UI.

P1 parity expansion: audio-to-SongMap, Nashville numbers, beat-following playback, stem mixer, voice notes, sound cue, cloud sync, advanced version/conflict handling.

P2 differentiation: Live Detection, Change Genre, Follow Your Instrument, MIDI/foot pedal, scheduling, service planner, presentation integrations.

## Release gates

Do not advance because screens exist. Require acceptance criteria, tests, lint/build, known limitations, physical-device validation for network/audio features, and updated development status.
