# File And Type Organization

Use this file when shaping Swift source files and type boundaries.

- Always use a separate source file for each type.
- Name files after the type (`MyType.swift`).
- Use focused extension files for distinct responsibilities (`MyType+Functionality.swift`).
- For protocol-conformance files, use `MyType+ProtocolName.swift`.
- Use PascalCase file names.

In each Swift file, prefer this order:

1. imports
2. log channels (if any)
3. main type definition
4. helper types/extensions
5. `#Preview` at the bottom for SwiftUI view files

## Type organization

For classes/structs, prefer this order:

1. stored properties
2. initializers
3. computed properties
4. public methods
5. private methods (often in private extensions)

Declare nested types after the members that give the type its purpose, so the
main type's state and behaviour are what a reader sees first. Prefer a same-file
extension after the primary definition. When a nested type must be declared in
the primary definition, place it at the end of that definition. This applies to
nested protocols, classes, structs, enums, and type aliases, however small.

For enums, prefer:

1. cases
2. static constants/factories
3. computed properties

For protocols, prefer:

1. properties
2. methods

## Documentation comments

- Add `///` documentation comments to all declarations (types/members/cases etc), including private ones.
- A member that satisfies a protocol requirement may rely on the protocol's documentation when a linter cannot tell protocol members from new ones. Opt out explicitly, for example with a file-level `swift-format-ignore-file` comment, and still document the type and any members the protocol does not declare.
- Don't insert a blank line between the `///` comment and the declaration it is attached to.
- Do insert a blank line between doc+declaration blocks, to visually separate them.
- Explain intent, behavior and intended usage in doc comments, not just the symbol name.
- Document individual parameters or return values if they are not obvious.
- Add inline comments only where intent is not obvious.
- For types that are key to the library or app, apply the significant-type documentation
  criteria in `baseline:standards`' required `references/implementation.md`. Explain the
  concrete responsibility, owned state and how callers use the type; for services, describe
  the roles of any distinct state, operation and access interfaces.

## Log Channels

When the `elegantchaos/Logger` package is in the dependencies:

- Give each service or subsystem its own named channel and leave it disabled by default. Use a natural-language name, such as `Channel("Commands")`.
- Add diagnostics at useful points in the code you touch, such as operation boundaries and failures. Use the channel's `debug(_:)` for development diagnostics so release builds skip the logging and message evaluation.

## Header Comments

Add our standard header comment at the top of all Swift files:

```swift
// -=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-
//  Created by Sam Deane on 28/01/2026.
//  Copyright © 2026 Elegant Chaos Limited. All rights reserved.
// -=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-

```

Update the dates accordingly. Keep the author as `Sam Deane`, and the copyright
as `Elegant Chaos Limited`. Do not insert the agent name or other names.
