# Toolchain And Platform Expectations

Use this file when deciding which Swift language and platform conventions should apply.

- Target the latest Swift for new projects (see https://www.swift.org/install/)
- Target the latest system for Apple-focussed projects (see https://developer.apple.com/platforms/)
- Require Swift 6.4 or later, in Swift 6 language mode. Packages declare `// swift-tools-version: 6.4`.
- Use the same concurrency settings in every target. `swift:concurrency` owns them in its `references/isolation.md`.
- Always prefer Swift 6+ modern idioms.
- Do not assume all targets in a multi-target workspace use identical build settings; verify toolchain and deployment expectations before applying broad migrations.

## Warnings Are Errors

Our own code builds without warnings, and the build enforces that as far as it can. Every target treats all warnings as errors, including tests and deprecations.

- **Packages:** add `.treatAllWarnings(as: .error)` to every target. The loop in `swift:concurrency`'s `references/isolation.md` includes it. Do not use `unsafeFlags` for this, because it stops other packages from depending on ours.
- **Xcode targets:** set `SWIFT_TREAT_WARNINGS_AS_ERRORS = YES` once in the project's configuration.

The package setting does not affect the package's dependencies, or projects that fetch the package by URL.

A build can still pass with warnings, because the compiler keeps some as warnings whatever the setting. SwiftUI marks `View` as `@preconcurrency`, so calling a view's helper from outside the main actor is one of them. Read the build's output, and treat every warning in our code as a failure.

Fix the cause of a warning. Do not silence it. When a warning cannot be fixed yet, such as a deprecation with no replacement, make only that group a warning again, in only the affected target. Say why in a comment:

```swift
// Nothing replaces `oldCall()` until macOS 28.
.treatWarning("DeprecatedDeclaration", as: .warning)
```

When adopting this in an existing project, fix its current warnings first, as the modernization rule in `baseline:standards` describes.

## Legacy Projects

If an existing project or target is using Swift 5 language mode:

- Migrate to Swift 6.4 and Swift 6 language mode if trivial, otherwise suggest a migration path.
- Implement new code with Swift 6 migration in mind.
- Prefer modern concurrency-safe patterns where practical.
- Consider splitting code into multiple packages to ease migration.
- Mark UI-facing types `@MainActor`.
- Implement changes in a migration-friendly style.

## Building And Xcode's Tools

Build and test as `swift:validation` describes. It prefers `agt`, then Xcode's MCP tools, then `xcodebuild` or SwiftPM.

When the Xcode MCP is configured and the project is Xcode-based, also use its tools for work `agt` does not do:

- `DocumentationSearch`: check API availability and correct usage before writing code.
- `RenderPreview`: look at SwiftUI views in Xcode Previews.
- `ExecuteSnippet`: try out a code snippet in the context of a source file.
- `XcodeRead`, `XcodeWrite` and `XcodeUpdate`: work with Xcode project files.
