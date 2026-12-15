# Test Strategy

- Version: 1.0
- Status: Initial quality plan

## 1. Principles

- Test domain behavior independently of Android UI.
- Use deterministic fake clocks and transports for live-session tests.
- Test migrations with realistic prior database versions.
- Treat offline/reconnect as first-class behavior.
- Use physical devices for network, audio, Bluetooth, and lifecycle validation.
- Compilation alone is not a release gate.

## 2. Test layers

### Unit tests
- Chord parsing/formatting.
- Transposition across all pitch classes.
- Nashville number conversion.
- Bar/beat positioning and subdivisions.
- Arrangement validation.
- Setlist override isolation.
- Permission policy.
- Live reducer and sequence handling.
- Sync conflict detection.
- Metronome timing calculations.

### Database/repository
- Room CRUD and migrations.
- Referential integrity.
- Offline operation queue.
- Tombstones and deletion recovery.
- Private-note isolation.
- File metadata and checksum validation.

### Integration
- Repository + Room + sync worker.
- LAN host/client protocol.
- Join token expiry/revocation.
- Event acknowledgement and replay.
- Snapshot recovery after sequence gaps.
- Cloud RLS/storage when enabled.
- Audio controller and audio focus.

### UI
- Create/edit song.
- Add/reorder sections.
- Transpose and switch notation.
- Create setlist and event override.
- Invite/join team.
- Switch musician role/instrument.
- Enter/exit Practice and Live.
- Show disconnected/reconnecting/conflict states.

### Physical devices
- At least two Android devices for LAN prototype; three before collaboration beta.
- Wi-Fi router with internet disabled but local network active.
- Router with client/AP isolation enabled to verify failure handling.
- Screen off/on, background/foreground, process death.
- Bluetooth route changes.
- Audio focus interruption by call/notification.
- Low-memory and battery saver.
- Phone and tablet screen sizes.

## 3. Critical acceptance scenarios

### Song data
1. Create song with lyrics, chords, sections, BPM, key, and meter.
2. Kill/reopen app; content remains.
3. Transpose through 12 semitones and return to original.
4. Unsupported chord syntax is preserved or flagged, never silently corrupted.
5. Event-specific arrangement edit does not alter master song.

### Collaboration
1. MD creates team and invitation.
2. Musician joins with selected role/instrument.
3. MD changes shared chart; connected musician sees new revision.
4. Private note is not visible to MD or other musicians.
5. Role/instrument note is visible only to authorized targets.

### LAN live session
1. Host creates session with Wi-Fi enabled and internet disabled.
2. Two or more clients join through discovery or QR.
3. MD sends next-section cue; clients display it.
4. Duplicate event is ignored.
5. Missing sequence triggers snapshot/replay.
6. Client reconnects and restores current song/section.
7. Invalid/expired token is rejected.
8. Host ends session; clients leave live mode safely.

### Practice/audio
1. Metronome supports BPM and meter.
2. Count-in precedes playback.
3. Section loop repeats correct range.
4. Stem mute/solo/gain affects only expected tracks.
5. Audio route change does not crash playback.
6. Audio focus follows defined pause/duck policy.
7. Lifecycle does not leak audio resources.

### Offline/cloud
1. Create/edit offline and restart app; edits remain.
2. Reconnect; queued operations sync once (idempotently).
3. Concurrent edit to same chord grid triggers conflict handling.
4. Non-overlapping metadata changes merge only under documented rules.
5. Cloud-disabled user can still use local/LAN features.

## 4. Performance targets

Targets to measure, not guarantees:
- Cached SongMap opens under 500 ms on representative mid-range hardware.
- LAN cue delivery p95 under 300 ms on controlled network.
- Session recovery within five seconds after network returns.
- No audible drift in a single-device multistem practice session over five minutes; numeric tolerance set during audio spike.
- No main-thread blocking during playback or cue processing.

## 5. Release checklist

- [ ] Unit and integration suites pass.
- [ ] UI smoke tests pass.
- [ ] Lint/static analysis pass.
- [ ] Debug and release builds succeed.
- [ ] Room migration tests pass.
- [ ] Offline/reconnect scenarios pass.
- [ ] Physical-device LAN test passes.
- [ ] Audio lifecycle tests pass for changed audio code.
- [ ] Accessibility review completed.
- [ ] Privacy/permission review completed.
- [ ] Known limitations and release notes updated.
