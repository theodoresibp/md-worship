# Data Model — Initial Logical Schema

- Version: 1.0
- Status: Logical model; SQL migrations follow architecture approval.

## 1. Principles

- Stable UUIDs across local and cloud stores.
- Musical structure is structured data, not one opaque text blob.
- Separate master song, arrangement, and event-specific overrides.
- Separate private notes from team-visible notes.
- Syncable entities carry revision and audit metadata.
- Audio binaries live in file/object storage; database stores metadata and references.
- Preserve original key, tempo, and meter when applying overrides.

## 2. Core entities

### Identity and teams
- User: id, displayName, auth reference, avatarUri, createdAt, updatedAt.
- Organization: id, name, ownerUserId, createdAt, updatedAt.
- Team: id, organizationId, name, description, timestamps.
- TeamMembership: id, teamId, userId, role, status, joinedAt; unique team/user.
- Instrument: id, canonicalName, category, displayName, sortOrder.
- MemberInstrument: id, membershipId, instrumentId, isPrimary.
- Invitation: id, teamId, tokenHash, permissionPreset, expiresAt, maxUses, useCount, revokedAt, createdBy.

### Music library
- Song: id, ownerTeamId (nullable for personal library), title, artist, composer, sourceName, language, genre, tags, originalKey, originalTempoBpm, numerator, denominator, copyrightNotice, sourceUrl, createdBy, timestamps, archivedAt, revision, syncState.
- SongSection: id, songId, sectionType, label, ordinal, repeatCount, defaultDynamic, notes, startBar, barCount, revision.
- SongBar: id, sectionId, ordinal, beatsPerBar, optional absolute bar index and duration metadata.
- ChordEvent: id, songId, sectionId, barId, beatPosition (fractional subdivisions supported), chordRoot, quality, extensions, bassNote, displayText, source (manual/detected/imported), confidence, revision.
- LyricLine: id, songId, sectionId, barId, text, ordinal, language, optional timing metadata.
- LyricSegment: id, lyricLineId, text, beatPosition; for word/syllable alignment when needed.
- SongArrangement: id, songId, name, description, keyOverride, tempoOverride, meterOverride, version, isDefault, createdBy, timestamps, revision.
- ArrangementSection: id, arrangementId, sourceSectionId, sectionType, label, ordinal, repeatCount, dynamicLevel, transitionType, notes.
- ArrangementInstrument: id, arrangementSectionId, instrumentId, participation (PLAY/TACET/OPTIONAL/CONDITIONAL), instruction, soundCue, ordinal.
- ArrangementChordOverride: id, arrangementSectionId, chordEventId, beatPosition, chordPayload.

### Events and setlists
- WorshipEvent: id, teamId, title, startsAt, timezoneId, venue, theme, description, status, createdBy, timestamps.
- Setlist: id, teamId, eventId, name, description, createdBy, revision, timestamps.
- SetlistItem: id, setlistId, songId, arrangementId, ordinal, keyOverride, tempoOverride, notes, transitionIn, transitionOut, durationEstimateSeconds, revision.
- EventAssignment: id, eventId, membershipId, roleLabel, instrumentId, status, notes.

### Collaboration and notes
- Annotation: id, teamId, songId, arrangementId, setlistItemId, authorMembershipId, scope (TEAM/ROLE/INSTRUMENT/PRIVATE), targetRole, targetInstrumentId, contentType (TEXT/VOICE), textContent, audioAssetId, timestamps, deletedAt, revision.

### Audio
- AudioAsset: id, ownerTeamId, songId, uploadedBy, assetType (REFERENCE/STEM/VOICE_NOTE/EXPORT), displayName, mimeType, sizeBytes, durationMs, checksum, localUri, remoteObjectKey, sampleRateHz, channels, createdAt.
- StemTrack: id, audioAssetId, songId, arrangementId, instrumentId, trackName, ordinal, defaultGain, alignmentOffsetMs, isMutedByDefault.

### Live and synchronization
- LiveSession: id, teamId, setlistId, hostMembershipId, status, protocolVersion, startedAt, endedAt, currentSetlistItemId, currentSectionId, stateVersion, nextSequenceNumber.
- LiveParticipant: id, sessionId, membershipId, displayName, selectedRole, instrumentId, connectionState, joinedAt, lastSeenAt, lastAckSequence.
- LiveEvent: id, sessionId, sequenceNumber, eventType, payloadJson, issuedAt, issuedByParticipantId; unique session/sequence.
- SyncOperation: id, entityType, entityId, operationType, payloadJson, baseRevision, idempotencyKey, createdAt, attemptCount, lastError, status.
- AuditEntry: id, teamId, actorUserId, entityType, entityId, action, summary, createdAt.

## 3. Key relationships

- Organization has many Teams.
- Team has many Users through TeamMembership.
- Team has many team-owned Songs, Events, and Setlists.
- Song has many Sections, ChordEvents, LyricLines, and Arrangements.
- SongArrangement has many ArrangementSections.
- ArrangementSection has many ArrangementInstruments.
- Setlist has many SetlistItems.
- WorshipEvent has many EventAssignments.
- LiveSession has many Participants and LiveEvents.
- AudioAsset may have multiple StemTracks where appropriate.

## 4. Invariants

1. SetlistItem overrides never mutate master Song.
2. Chord positions support fractional beat subdivisions.
3. Letter/Nashville display is a presentation preference; canonical chord data remains transposable.
4. Draft sections may have zero bars; approved arrangements must validate timing.
5. PRIVATE annotations must not be shared with team members.
6. Voice-note assets inherit annotation access scope.
7. Live event sequence is unique and monotonic per session.
8. Replayed live events are idempotent.
9. Shared deletion uses tombstones until sync policy permits purge.
10. Server checks team membership for every team-owned record.

## 5. Chord representation

Do not store only a display string such as C/E. Store normalized chord payload:
- root pitch class (0–11),
- quality (major/minor/diminished/augmented/suspended/power/custom),
- extensions and alterations,
- optional bass pitch class,
- optional source spelling.

Parser/formatter converts between canonical payload and display text. Preserve unsupported/custom chord labels rather than silently changing them.

## 6. Pending schema decisions

- Whether SongBar is stored or derived from section meter and chord events.
- Compound meters and tuplets representation.
- Lyric alignment granularity in first release.
- Tempo/meter maps within a song.
- Arrangement snapshots vs structured deltas.
- Audio and voice-note quota/retention policy.
