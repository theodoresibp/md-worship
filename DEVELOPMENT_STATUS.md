# Development Status

Last updated: 2026-12-15

## Current phase
Product definition and technical planning.

## Repository state
- Repository initialized with project documentation.
- Android application source code has not been created.
- No build, test, or APK result exists yet.
- Product name remains a working codename: MD Worship.

## Completed
- [x] Confirmed repository target: theodoresibp/md-worship.
- [x] Reviewed public Lyra App Store feature description and public version 1.1 notes.
- [x] Drafted Product Requirements Document.
- [x] Drafted Lyra feature parity matrix.
- [x] Drafted proposed system architecture.
- [x] Drafted initial logical data model.
- [x] Drafted roadmap and sprint plan.
- [x] Drafted UX guidelines.
- [x] Drafted test strategy.
- [x] Added AI agent instructions.

## In progress
- [ ] Product-owner review of scope and priority.
- [ ] Validate architecture through technical spikes.
- [ ] Decide initial app language (Indonesian, English, or bilingual).
- [ ] Decide minimum Android version and device matrix.
- [ ] Confirm first alpha emphasis: LAN live direction or SongMap editing.

## Known risks
- Audio-to-SongMap quality and on-device runtime are unvalidated.
- Live Detection and Follow Your Instrument need signal-processing feasibility work.
- Change Genre may require model hosting/licensing and substantial compute/storage.
- Stem mixer complexity depends on formats, track count, and device performance.
- LAN discovery can be affected by router client isolation and Android permission/lifecycle constraints.
- Multi-device audio playback synchronization is not promised; initial stem mixer is local practice playback.
- Cloud sync and LAN session transport are intentionally separate paths.

## Next recommended task
Review the planning baseline, then implement Phase 0:
1. ADRs for local-first persistence, LAN protocol, audio engine, SongMap model, cloud provider.
2. Android project skeleton and CI.
3. Two-device LAN WebSocket proof of concept.
4. SongMap model + Room persistence proof of concept.
5. Single-device metronome and multistem playback feasibility spike.

## Test/build status
Not run. No Android source project exists yet.
