# 0006 Explicit Swift Isolation

Status: Accepted

Date: 2026-12-26

## Decision

Swift targets keep the language's default isolation and turn on Approachable Concurrency, with Swift 6.4 as the minimum.

If it matters where code runs, the source says so. The [isolation conventions](../../plugins/swift/skills/concurrency/references/isolation.md) say how.

## Alternatives considered

Isolating to the main actor by default was rejected, for whole projects and for UI packages alone. Code could no longer be read without knowing its build settings.
