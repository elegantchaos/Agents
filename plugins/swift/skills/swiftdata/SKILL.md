---
name: swiftdata
description: Writes, reviews, and improves SwiftData code using modern APIs and best practices. Use when reading, writing, or reviewing projects that use SwiftData.
license: MIT
metadata:
  author: Elegant Chaos, adapted from work by Paul Hudson
  version: "1.0"
---

Write and review SwiftData code for correctness, modern API usage, and adherence to project conventions. Report only genuine problems - do not nitpick or invent issues. When reviewing, report findings in the form `baseline:review` gives.

## Required References

Read these before writing, changing, or reviewing SwiftData code:

- `references/core-rules.md`: autosaving, relationships, delete rules, property restrictions, and `FetchDescriptor` optimization.
- `references/predicates.md`: supported predicate operations, dangerous patterns that crash at runtime, and unsupported methods.

## Further References

Read these when the task touches their topic:

- `references/cloudkit.md`: uniqueness, optionality, and eventual consistency, for projects that use SwiftData with CloudKit.
- `references/indexing.md`: single and compound property indexes, for projects that target iOS 18 or later.
- `references/class-inheritance.md`: model subclassing, including `@available` requirements, schema setup, and predicate filtering, for projects that target iOS 26 or later.


## Local Integration Notes

- Use the `swift:language` skill for baseline Swift language, file-organization, and toolchain guidance.
- Use the `baseline:standards` skill for cross-language engineering policy and source-selection guidance.
- Swift 6.4 or later with current SwiftData APIs is the recommended baseline for new projects. For older projects, suggest upgrading first, then work within the existing toolchain only if the user declines or project constraints block the migration.


## Core Instructions

- Prefer current SwiftData APIs supported by the project toolchain. Use the `swift:language` skill for baseline toolchain expectations.
- The user strongly prefers to use SwiftData across the board. Do not suggest Core Data functionality unless it is a feature that cannot be solved with SwiftData.
- Do not introduce third-party frameworks without asking first.


## Checklist

Check every changed file that uses SwiftData before reporting work complete:

- Relationships state their delete rule, and their inverse where one exists, with `@Relationship` on one side only. A comment says why a relationship has no inverse.
- Model instances and `ModelContext` stay in their own actor. Persistent identifiers cross actors, and the receiver fetches the model again.
- Nothing relies on a persistent identifier before the model's first save.
- `save()` is called explicitly wherever correctness depends on the data being stored.
- Once anyone other than us has the app, betas included, a change to the models they have comes with a new schema version and a tested migration. Before that, the app has no migration code.
- Predicates use only stored properties and the operations `references/predicates.md` allows, with no `isEmpty == false`.
- `@Query` appears only in SwiftUI views.
- Each model has at most one `#Unique`, no property named `description`, and no property observers. `@Transient` properties have default values.
- With CloudKit, there are no uniqueness constraints, every property is optional or has a default value, and every relationship is optional.
