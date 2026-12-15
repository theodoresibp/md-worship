# System Architecture

- Version: 1.0
- Status: Proposed; validate through technical spikes before locking.

## 1. Goals

- Offline-first: local content works without account or internet.
- LAN-first live transport: live sessions do not depend on cloud connectivity.
- Optional cloud: backup, remote sharing, and cross-network collaboration.
- Audio isolated from UI state.
- Deterministic live state with recovery from missed events.
- Testable domain logic independent of Android framework classes.
- Server-side cloud authorization and scoped LAN credentials.

## 2. High-level components

    Android App
      Compose UI
        Library / SongMap / Setlist / Team
        Practice / Stem Mixer / MD Live / Musician Live
      Presentation: ViewModels, UI state, navigation
      Domain: use cases, entities, validation, permissions
      Data:
        Room local database
        Repository, sync queue, conflict resolver
        File storage for audio, stems, voice notes, exports
        Optional remote API adapter
      Realtime:
        LAN host/client transport
        Session reducer and event journal
        Optional cloud realtime notifications
      Audio:
        Playback, metronome, mixer
        Audio focus and lifecycle coordinator
        Analysis interfaces

    Optional Cloud
      Supabase Auth / PostgreSQL / Storage / Realtime
      RLS, invitation service, backup

## 3. Proposed Android stack

- Kotlin.
- Jetpack Compose and Material 3.
- Navigation Compose.
- Room for structured local data.
- DataStore for preferences.
- Coroutines and Flow.
- Hilt or one equivalent DI framework.
- WorkManager for deferred sync/downloads.
- Media3 for supported reference playback.
- Android Audio APIs; evaluate Oboe for low-latency/multitrack needs.
- Ktor for LAN WebSocket host/client.
- Android NSD (mDNS/DNS-SD) for discovery, with QR/session-code fallback.

Use stable compatible dependency versions at implementation time. Avoid unnecessary libraries.

## 4. Suggested module boundaries

Start as a modular monolith and split only when justified:
- app: composition root, navigation, lifecycle.
- core:model: domain models and value objects.
- core:database: Room entities, DAOs, migrations.
- core:designsystem: typography, colors, reusable components.
- core:network: remote API and transport primitives.
- core:sync: outbox, revisions, conflict policy.
- core:audio: playback, metronome, mixer abstractions.
- feature:library, songmap, arrangement, setlist, team, practice, live, settings.

## 5. Local-first data flow

1. UI action enters a ViewModel.
2. ViewModel invokes a domain use case.
3. Use case validates and writes through a repository.
4. Repository commits to Room transactionally.
5. UI observes Room Flow and updates immediately.
6. If cloud sync is enabled, an outbox operation is created in the same local transaction.
7. Worker sends operation with idempotency key and base revision.
8. Server accepts, rejects, or returns conflict.
9. Repository updates sync state and exposes conflict resolution.

Room is the device's immediate source of truth. Network must not block cached chart access.

## 6. LAN live session

### Topology
For the first implementation, one Android device acts as MD host and other devices join over the same Wi-Fi network. Host is authoritative for live state. Host migration is out of scope for v1.

### Discovery and join
- Host advertises a local service through Android NSD/mDNS.
- MD can show a QR containing a short-lived session descriptor.
- Client discovers or scans and completes a join handshake.
- Descriptor contains no permanent account secret.
- Use random session ID, short-lived join token, protocol version, and host endpoint.
- Manual code/IP fallback if discovery fails.

### Transport
Ktor WebSocket over LAN is the proposed first transport.
- Keep transport behind an interface.
- Some routers block peer traffic; document AP/client isolation as venue limitation.
- Define foreground-service and lifecycle behavior for a host during live operation.
- Do not host indefinitely in background without user-visible, platform-compliant behavior.

### Event envelope
Every event includes protocolVersion, sessionId, eventId, sequenceNumber, type, issuedAt, payload, and optional expectedStateVersion.

Clients must:
- deduplicate eventId,
- detect sequence gaps,
- acknowledge critical state transitions,
- request a full snapshot when behind,
- apply events through deterministic reducer,
- never rely on wall-clock alone for ordering.

### Reliability
- Heartbeat and timeout.
- Exponential reconnect.
- Snapshot on join/reconnect.
- Bounded event journal for replay.
- Acknowledgement for critical actions.
- Visible connection status.
- If host disappears, clients show session unavailable; no silent host election in v1.

Target p95 cue display under 300 ms on a controlled LAN is a measurement target, not a universal guarantee.

## 7. Cloud collaboration

Supabase is the proposed provider for authentication, team/library persistence, PostgreSQL, object storage, and optional remote realtime notifications.

Supabase Realtime is not the sole transport for LAN sessions. The LAN path must work with internet disabled while Wi-Fi remains connected, subject to router peer isolation.

Use RLS and least privilege. Never embed service-role credentials in the APK.

## 8. Sync and conflict strategy

- Syncable entities carry id, revision, updatedAt, updatedBy, and tombstone/deletedAt.
- Client operations include baseRevision and idempotency key.
- Server rejects stale conflicting writes or returns conflict payload.
- Non-overlapping changes may merge only when deterministic and safe.
- Concurrent edits to same chord grid, section ordering, or arrangement require explicit resolution.
- Personal notes are isolated from shared notes.
- Setlist overrides do not mutate master song.
- Shared deletion uses tombstones until retention/sync policy permits purge.

Do not use naive last-write-wins for musical content.

## 9. Audio architecture

Separate interfaces:
- AudioAssetRepository
- PlaybackController
- MetronomeEngine
- StemMixer
- AudioAnalysisEngine
- FollowInstrumentEngine

Prioritize correctness and supported formats before advanced DSP.

Stem playback requirements:
- aligned start offsets,
- independent gain/mute/solo,
- shared transport position,
- audio focus handling,
- lifecycle-safe release and recovery.

Required feasibility spikes:
1. Multi-track playback on target devices.
2. Latency/drift over a representative 3–5 minute session.
3. Audio focus interruption and Bluetooth route changes.
4. On-device chord/beat/section analysis runtime and accuracy.
5. Live instrument detection under realistic room noise.

Do not promise sample-accurate synchronized playback across separate phones. Initial stem mixer is a local practice tool.

## 10. Security

- Cloud authorization enforced by backend policies.
- LAN token scoped to one session and expires.
- Optional PIN/passphrase for admission.
- No permanent credentials in QR payload.
- Validate incoming LAN messages and limit size/rate.
- Voice/audio files restricted to authorized team members.
- Redact secrets and private content from logs.
- Explain microphone and file permissions.

## 11. Privacy-safe observability

Capture app/protocol versions, connect/disconnect, event gaps, sync queue failures, playback state transitions, and crash diagnostics where configured.

Never log raw lyrics, private notes, access tokens, or user audio.

## 12. Decisions to validate

| Decision | Proposal | Validation |
|---|---|---|
| Local database | Room | Offline CRUD and migration spike |
| Cloud | Supabase | Auth, RLS, storage, sync spike |
| LAN transport | Ktor WebSocket | Two/three-device prototype |
| Discovery | NSD/mDNS + QR | Common-router tests |
| Playback | Media3 first; evaluate Oboe | Multistem prototype |
| Analysis | On-device preferred | Accuracy/runtime benchmark |
| DI | Hilt | Build/test setup |

## 13. Required Architecture Decision Records

- ADR-001: local-first persistence and sync.
- ADR-002: LAN host/client protocol.
- ADR-003: audio playback engine.
- ADR-004: canonical SongMap model.
- ADR-005: cloud backend and authorization.
