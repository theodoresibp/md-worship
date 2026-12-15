# MD Worship

Android-first music direction and worship-team collaboration platform.

MD Worship is an original product inspired by publicly documented workflows in Lyra: Church Musician Tools. It aims to bring song mapping, arrangement, setlists, rehearsal, stem playback, and live direction into one coherent workspace.

> MD Worship is a working product/repository codename. Final branding is undecided.

## Project phase

Product definition and technical planning. No Android implementation, build, test, or APK is claimed yet.

## Start here

- [Product Requirements Document](docs/PRD.md)
- [Lyra feature parity matrix](docs/FEATURE_PARITY.md)
- [System architecture](docs/ARCHITECTURE.md)
- [Initial data model](docs/DATA_MODEL.md)
- [Roadmap and sprint plan](docs/ROADMAP.md)
- [UX guidelines](docs/UX_GUIDELINES.md)
- [Test strategy](docs/TEST_STRATEGY.md)
- [AI agent instructions](AGENTS.md)
- [Development status](DEVELOPMENT_STATUS.md)

## Product principles

1. Android phones and tablets.
2. Offline-first access to downloaded songs, charts, setlists, and practice assets.
3. Local Wi-Fi collaboration that does not require internet.
4. Optional cloud sync and remote collaboration.
5. Musician-specific views and low-distraction live mode.
6. Versioned edits and explicit conflict handling; no silent overwrites.
7. Audio analysis and AI suggestions are reviewable.
8. A feature is complete only after acceptance criteria and tests pass.

## Lyra reference

The public App Store description lists SongMap generation from imported audio; chord, section, bar, beat and lyric editing; key, tempo and time-signature changes; letter and number chord display; chord suggestions; Live Detection; Change Genre; instrument participation; playback-following charts; stem mixer; metronome; Follow Your Instrument; playlists shared by link through iCloud; role-based musician views; shared, role, instrument and personal notes; voice notes; and update distribution. See the parity matrix for details.

We implement equivalent capabilities independently. Do not copy Lyra source code, branding, artwork, proprietary assets, or undocumented implementation.

## Initial engineering direction

- Kotlin, Jetpack Compose, Material 3
- Room as local source of truth
- Supabase/PostgreSQL for optional cloud identity and sync
- Separate local-network transport for internet-independent live sessions
- Media3 / Android audio APIs, with technical spikes before promising advanced DSP

Read AGENTS.md before making changes. Update DEVELOPMENT_STATUS.md after meaningful milestones.
