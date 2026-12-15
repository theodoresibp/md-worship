# AI Agent Instructions — MD Worship

Read this file and relevant documents under docs before changing code.

## Product context

MD Worship is an original Android-first app for Music Directors and worship teams. It is inspired by publicly described Lyra features but must use original code, UX, branding, and assets. Do not copy proprietary material.

## Current phase

The repository is in planning/documentation only. Check DEVELOPMENT_STATUS.md before assuming code or infrastructure exists.

## Working rules

1. Do not start implementation until the product owner approves the planning baseline or explicitly asks to proceed.
2. Work in small, reviewable increments with clear acceptance criteria.
3. Inspect the repository and preserve existing work before coding.
4. Never overwrite/delete files without reading them first.
5. Never commit secrets, signing keys, service-role credentials, private audio, or copyrighted content without permission.
6. Use Kotlin and Jetpack Compose unless an approved ADR changes the stack.
7. Separate UI, domain, persistence, networking, synchronization, and audio responsibilities.
8. Room is the local source of truth; chart access must not depend on network.
9. Local Wi-Fi sessions must work without internet; do not route LAN cues exclusively through cloud services.
10. Do not use naive last-write-wins for musical content.
11. Live events are idempotent and sequence-numbered; implement snapshot recovery.
12. AI/audio-derived results must be editable and must not silently replace verified content.
13. Treat audio focus, Bluetooth routing, and Android lifecycle as high-risk; test and validate on physical devices.
14. Do not report placeholder screens as completed features.
15. Avoid premature abstractions and unnecessary dependencies.

## Definition of done

A feature is complete only when acceptance criteria pass, business logic and persistence work, errors and permissions are handled, offline behavior is defined, relevant tests pass, lint/build pass, and documentation/status are updated.

## Required end-of-task report

Summarize files changed, behavior implemented, tests/build commands and actual results, known limitations, and next recommended task.

Never claim tests/builds ran if they did not.
