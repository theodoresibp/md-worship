# Product Requirements Document — MD Worship

- Version: 1.0
- Status: Proposed baseline for product-owner review
- Date: 2026-12-15
- Platform: Android-first

## 1. Product summary

MD Worship is an Android application for Music Directors (MDs), worship leaders, instrumentalists, and vocalists. It combines song maps, arrangement preparation, setlists, team collaboration, rehearsal tools, and live musical direction.

It is inspired by publicly documented Lyra: Church Musician Tools capabilities. The goal is feature parity with the verified public feature set, followed by improvements for real church workflows. This is an independent implementation, not a port or copy of Lyra code, design assets, or branding.

## 2. Problem

Worship teams often coordinate through separate documents, chat messages, chord websites, and audio files. Members can prepare from different song versions or keys; chord charts, lyrics, structures, and instrument cues are disconnected; last-minute changes are hard to distribute; rehearsal playback requires separate tools; and venue internet may be unreliable.

## 3. Goals

1. Give every member a reliable, readable version of the current song map and arrangement.
2. Let MDs prepare services and communicate changes efficiently.
3. Keep downloaded charts and setlists available offline.
4. Support local Wi-Fi collaboration without internet.
5. Provide practical rehearsal playback, metronome, and stem controls.
6. Offer optional cloud sharing and synchronization.
7. Make audio-derived maps and AI recommendations editable and transparent.
8. Support phones and tablets, including landscape live mode.

## 4. Non-goals for the first release

- Replacing a DAW or multitrack recording workstation.
- Replacing church presentation software in the MVP.
- Guaranteeing sample-accurate synchronized playback across arbitrary phones.
- Bundling unlicensed copyrighted lyrics or recordings.
- Automatically changing approved arrangements without confirmation.
- iOS or web clients in the initial delivery.
- Full church administration, giving, or attendance management.

## 5. Personas and permissions

### Music Director
Owns service setlists and approved arrangements, leads live progression, sends cues, manages session permissions, and can edit shared content.

### Worship leader
Coordinates vocals and song flow; edits vocal notes and permitted arrangements.

### Musician
Uses an instrument-specific chart, receives cues, sees section participation, and maintains private practice notes.

### Vocalist
Reads lyrics, key, vocal entries, harmony assignments, and vocal-specific instructions.

### Team administrator
Manages team membership, invitations, roles, and access.

A user may hold multiple roles. Permissions are capabilities, not merely labels.

## 6. Core user journeys

### Prepare a song
1. Create a song manually or import a user-provided audio reference.
2. Build/review sections, bars, beats, chords, lyrics, key, tempo, and meter.
3. Correct detected content in the SongMap editor.
4. Define instrument participation and instructions per section.
5. Save an arrangement version and add notes.

### Prepare a service
1. Create an event and setlist.
2. Add and order songs.
3. Set event-specific key, tempo, arrangement, and transitions.
4. Assign team members and instruments.
5. Share via invitation link or QR.
6. Members cache charts and approved audio.

### Rehearse
1. Open a song/setlist in Practice Mode.
2. Play reference audio with the map following beat-by-beat.
3. Adjust metronome, tempo where supported, section loop, and stem levels.
4. Add shared, scoped, or private notes.
5. Review changes before service.

### Lead live
1. MD starts a session.
2. Members join through LAN discovery, QR, or session code.
3. Devices receive approved setlist and session state.
4. MD broadcasts section cues, repeats, skips, count-ins, and notes.
5. Devices recover state after temporary disconnection.

### Work offline
Downloaded songs, setlists, and permitted audio remain available. Local Wi-Fi sessions work without internet. Changes queue locally for optional cloud synchronization.

## 7. Functional requirements

Priority: P0 = first usable release; P1 = feature-parity expansion; P2 = advanced; Spike = prove feasibility before commitment.

### Song library and SongMap
- P0: create, edit, search, favorite, duplicate, and archive songs.
- P0: title, artist/source, key, BPM, meter, lyrics, sections, and chords.
- P0: Intro, Verse, Pre-Chorus, Chorus, Bridge, Instrumental, Interlude, Breakdown, Build, Tag, Ending, and custom sections.
- P0: chord/lyric chart rendering and transposition without destroying source key.
- P1: letter chords and Nashville numbers.
- P1: capo, chord diagrams, bar/beat chord placement and drag editing.
- P1: undo/redo, autosave, version history, portable import/export.
- P1: multiple arrangements per song.

### Audio-to-SongMap and music intelligence
- P1/Spike: import audio and generate candidate sections, bars/beats, chords, lyrics, key, tempo, and meter.
- P1: detected content is editable and marked unverified until approved.
- P2/Spike: chord substitutions and passing-chord suggestions with preview.
- P2/Spike: Live Detection: listen to a played instrument part after count-in and propose chord placements.
- P2/Spike: Change Genre: generate an alternate stylistic backing preview, subject to licensing and compute feasibility.
- P2: confidence indicators and review queue.
- Do not send user audio to external services without disclosure and consent.

### Arrangement and instrument views
- P0: assign instrument participation per section: PLAY, TACET, OPTIONAL, CONDITIONAL.
- P0: shared, role-specific, and instrument-specific instructions.
- P1: guitar, bass, drums, keys, vocal, and custom instrument views.
- P1: arrangement versions and per-setlist overrides.
- P2: MIDI, Bluetooth MIDI, foot pedal, page-turner integrations.

### Practice and playback
- P0: metronome with BPM and meter.
- P1: reference playback with synchronized chart position when timing data exists.
- P1: section loop, count-in, previous/next song, transport controls.
- P1: imported multitrack/stem mixer: vocals, keys, guitar, bass, drums, custom tracks.
- P1: per-stem level, mute, solo, master level, seek, loop.
- P1: spoken sound cue for section announcements.
- P2/Spike: Follow Your Instrument, with validated detection method.
- Handle Android audio focus and lifecycle predictably.

### Setlists and events
- P0: create, rename, duplicate, reorder, and share playlists/setlists.
- P0: event-specific arrangement references.
- P1: service date, title, description, theme, notes, transitions, team assignments, templates, archive/history.

### Team collaboration and notes
- P0: teams, membership, invitations, roles, instrument assignment.
- P0: share via secure link/QR; join and select role/instrument where allowed.
- P0: shared updates with visible revision.
- P0: shared, role, instrument, and private notes.
- P1: typed and recorded voice notes, presence, connection state, offline queue, reconnect recovery, conflict resolution.
- P2: team scheduling and availability.

### Live Music Director Mode
- P0: MD starts/ends session and selects active setlist.
- P0: broadcast current song/section.
- P0: next/previous section, repeat, next song, stop.
- P0: INTRO, VERSE, CHORUS, BRIDGE, BUILD, DROP, GUITAR ONLY, KEYS ONLY, DRUMS STOP, FULL BAND, REPEAT, ENDING cues.
- P1: count-in, tempo/key update, acknowledgements, participant status, state recovery.
- P1: high-contrast musician live view.
- Live events use sequence numbers; clients detect gaps and ignore duplicates.

### Offline, cloud, and security
- P0: local persistence for songs, charts, setlists, settings.
- P0: local Wi-Fi session without internet.
- P1: optional account, cloud backup/sync, remote sharing.
- P1: file transfer progress and integrity checks.
- P0: team-scoped permissions, expiring/revocable invitation tokens, server-side authorization.
- Never embed service-role credentials in the APK.

## 8. Quality attributes

- Cached charts open quickly on mid-range Android devices.
- Local session cues remain resilient to transient Wi-Fi issues.
- Edits survive process death.
- No silent data loss on conflict.
- Scalable text, high contrast, touch targets, and TalkBack labels.
- Localization-ready; initial language remains a product decision.
- User audio and notes are private to authorized members.
- Battery and thermal impact are measured for audio analysis and long sessions.

## 9. Initial success targets

Targets to validate, not guarantees:
- Cached chart reachable in two taps or fewer from setlist.
- New member joins local session in under one minute.
- Cue display p95 under 300 ms on controlled LAN.
- Client recovers state within five seconds after network restoration.
- No confirmed data loss in offline/reconnect and concurrent-edit test suites.
- All P0 acceptance tests pass before public beta.

## 10. Release definitions

- Alpha: song library, editable SongMap, setlist, team join, offline storage, basic LAN session, basic live cues, metronome.
- Beta: cloud sync, role/instrument views, practice playback, stem mixer, notes/voice notes, robust session recovery.
- Advanced: audio-to-map, Live Detection, Change Genre, Follow Your Instrument, MIDI integrations, service planning enhancements.

## 11. Assumptions and open decisions

- Android is the first client.
- Product name is undecided; md-worship is the repository name.
- LAN collaboration cannot depend solely on cloud realtime.
- Supabase is a proposed cloud backend, subject to validation.
- Audio-analysis quality and model/runtime licensing require feasibility tests.
- Copyrighted lyrics/audio are user-supplied; no unlicensed catalog will be bundled.
- Minimum Android version and device matrix will be finalized after dependency/audio spikes.
- Lyra parity is limited to publicly documented capabilities; undocumented behavior is not assumed.
