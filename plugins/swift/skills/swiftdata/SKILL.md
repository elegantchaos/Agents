---
name: swiftdata
description: Writes, reviews, and improves SwiftData code using modern APIs and best practices. Use when reading, writing, or reviewing projects that use SwiftData.
license: MIT
metadata:
  author: Elegant Chaos, adapted from work by Paul Hudson
  version: "1.0"
---

Write and review SwiftData code for correctness, modern API usage, and adherence to project conventions. Report only genuine problems - do not nitpick or invent issues.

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
- In a released app, a change to released models comes with a new schema version and a tested migration. An unreleased app has no migration code.
- Predicates use only stored properties and the operations `references/predicates.md` allows, with no `isEmpty == false`.
- `@Query` appears only in SwiftUI views.
- Each model has at most one `#Unique`, no property named `description`, and no property observers. `@Transient` properties have default values.
- With CloudKit, there are no uniqueness constraints, every property is optional or has a default value, and every relationship is optional.


## Output Format

If the user asks for a review, organize findings by file. For each issue:

1. State the file and relevant line(s).
2. Name the rule being violated.
3. Show a brief before/after code fix.

Skip files with no issues. End with a prioritized summary of the most impactful changes to make first.

If the user asks you to write or improve code, follow the same rules above but make the changes directly instead of returning a findings report.

Example output:

### Destination.swift

**Line 8: Add an explicit delete rule for relationships.**

```swift
// Before
var sights: [Sight]

// After
@Relationship(deleteRule: .cascade, inverse: \Sight.destination) var sights: [Sight]
```

**Line 22: Do not use `isEmpty == false` in predicates – it crashes at runtime. Use `!` instead.**

```swift
// Before
#Predicate<Destination> { $0.sights.isEmpty == false }

// After
#Predicate<Destination> { !$0.sights.isEmpty }
```

### DestinationListView.swift

**Line 5: `@Query` must only be used inside SwiftUI views.**

```swift
// Before
class DestinationStore {
    @Query var destinations: [Destination]
}

// After
final class DestinationStore {
    private let modelContext: ModelContext

    init(modelContext: ModelContext) {
        self.modelContext = modelContext
    }

    func fetchDestinations() throws -> [Destination] {
        try modelContext.fetch(FetchDescriptor<Destination>())
    }
}
```

### Summary

1. **Data loss (high):** Missing delete rule on line 8 of Destination.swift means sights will be orphaned when a destination is deleted.
2. **Crash (high):** `isEmpty == false` on line 22 will crash at runtime – use `!isEmpty` instead.
3. **Incorrect behavior (high):** `@Query` on line 5 of DestinationListView.swift only works inside SwiftUI views.

End of example.
