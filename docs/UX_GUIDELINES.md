# UX and Interaction Guidelines

- Version: 1.0
- Status: Initial design direction

## 1. Design intent

The app serves two contexts:
1. Preparation/editing, where detail and control matter.
2. Rehearsal/live performance, where speed, readability, and low distraction matter.

Do not force both contexts into one overloaded screen.

## 2. Navigation

Suggested top-level destinations:
- Home / Today
- Songs
- Setlists
- Team
- Practice
- Settings

Live Mode is entered from a selected setlist/session and uses a dedicated full-screen experience.

MD and musician navigation may differ by permissions, but shared content remains consistent.

## 3. Visual direction

Create an original visual identity. Do not reproduce Lyra icon, layout, artwork, or distinctive assets.

- Dark stage theme for Practice and Live.
- Light/dark themes for library and editor.
- High-contrast chord and lyric surfaces.
- Clear section indicators.
- Large scalable typography.
- Avoid color as the only status indicator.
- Restrained motion; no decorative animation during live performance.

## 4. SongMap reading view

Show at a glance:
- Song title.
- Current key, BPM, and time signature.
- Current and next section.
- Chords aligned with lyrics or beat grid.
- Instrument participation and relevant instructions.
- Notes scoped to member role/instrument.

Support font/chord size, letter/Nashville display, auto-scroll, screen-awake option, landscape/tablet layout, and accessibility labels.

## 5. SongMap editor

- Tap a beat to add/edit chord.
- Drag chord with a clear drop target.
- Edit lyrics without shifting chord timing unexpectedly.
- Add/reorder sections.
- Undo/redo.
- Autosave indicator.
- Show offline/sync/conflict state.
- Preview before sharing an arrangement.
- Never silently present generated chords/lyrics as verified.

## 6. Musician views

- Guitar: chords, capo, diagrams if enabled, guitar cues.
- Bass: roots, bass notes, groove and entry cues.
- Drums: meter, section changes, groove/fill and dynamics.
- Keys: chord voicing, pad/piano layer notes, sound cues.
- Vocal: lyrics, key, entries, harmony assignments.
- Custom instruments: generic chart plus role-specific notes.

MD chooses whether an instruction is team-wide, role-specific, instrument-specific, or private.

## 7. Musician Live Mode

Prioritize:
1. Current song and section.
2. Current chord/lyric content.
3. Immediate cue.
4. Next section/song.
5. Connection/sync state.

Keep controls sparse. Avoid editing affordances and accidental menu triggers.

Provide large cue banner, current/next section, optional haptic/sound cue, manual scroll override, and reconnect banner that does not obscure chart content.

## 8. MD Live console

Make these actions obvious:
- Previous section.
- Next section.
- Repeat section.
- Next song.
- Stop/end session.
- Send cue.
- Count-in.
- Update tempo/key where authorized.

Disruptive actions require deliberate confirmation or an undo window. Avoid placing Stop beside Next without spacing.

## 9. Tablet and landscape

Use available width for MD console and chart preview. Do not merely stretch phone layouts. External display behavior requires a separate design.

## 10. Accessibility and reliability

- Comfortable touch targets following current Android guidance.
- TalkBack labels for transport/cue controls.
- Text scaling without clipping critical chart content.
- Contrast tested in stage lighting.
- Avoid flashing effects.
- Respect system audio/haptic preferences.
- Preserve chart content when network is lost.
