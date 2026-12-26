# Toolchain And Platform Expectations

Use this file when deciding which Swift language and platform conventions should apply.

- Target the latest Swift for new projects (see https://www.swift.org/install/)
- Target the latest system for Apple-focussed projects (see https://developer.apple.com/platforms/)
- Require Swift 6.4 or later, in Swift 6 language mode. Packages declare `// swift-tools-version: 6.4`.
- Use the same concurrency settings in every target. `swift:concurrency` owns them in its `references/isolation.md`.
- Always prefer Swift 6+ modern idioms.
- Do not assume all targets in a multi-target workspace use identical build settings; verify toolchain and deployment expectations before applying broad migrations.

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
