# Data flow, shared state, and property wrappers

It is important that SwiftUI body code and logic code be kept separate in order to make code easier to read, write, and maintain. That usually means placing code into methods rather than inline in the `body` property, but often also means carving functionality out into separate `@Observable` classes.

These rules help ensure code is efficient and works well in the long term. Treat value-type and reference-type inputs differently: keep large value inputs narrow, but do not split a view merely because it reads several independent properties of the same `@Observable` model.

For baseline observation-model guidance, follow the `swift:language` skill. The rules below cover SwiftUI-specific state ownership, bindings, and view-facing data flow.

## Local state

- Always declare `@State` as `private` (`@State private var`), and only own it in the view that created it. A non-private `@State` property becomes a parameter of the memberwise initializer, so its default expression, e.g. `M()`, is evaluated every time a parent constructs the view. Private state is excluded from the memberwise initializer, so the SDK 27 `@State` macro creates its initial value lazily, once per view lifetime. The compiler does not enforce `private`, so this is our rule: without it the default expression can run on every view initialisation, which is unexpected and can be a performance problem.
- Do not use `@State` for a value that never changes; use `private let`.
- Give a locally owned `@Observable` model `@State` storage. A plain `let` or `var` is recreated, and its state lost, whenever the parent re-evaluates and recreates the view.
- Do not create a `@State` model from a view input in `init`. State keeps the first model when the input later changes, so it goes stale. Store an optional model, create it in `.task(id: input)`, and only present results from a model whose input matches the current one.
- If a view stores a class instance that contains expensive-to-recompute data, e.g. `CIContext`, it can be stored using `@State` even though it is not an observable object. This effectively uses `@State` as a cache – storing something persistently, but not doing any change tracking on it since it's not an observable object.

## Observable models

- Prefer `@Observable` to `ObservableObject` for view-facing reference models.
- Mark a UI-facing `@Observable` model `@MainActor`, even in a target that defaults to the main actor. This keeps writes from racing with SwiftUI reads.
- Prefer `Equatable` types for frequently assigned stored properties of an `@Observable` model. Observation can then skip invalidation when a new value equals the old one.
- Observation is per stored property, not per field within a stored struct or per element of a stored collection. Expose frequently and independently observed fields as separate properties; cache a derived value rather than hiding a wide collection read behind a computed property.
- Pass a collection element directly to its row. Do not make every row look an element up again from the parent collection.
- Do not compute a derived value in a parent from frequently changing state and forward it to a child, e.g. `hasActiveFilter` from `searchText`. The parent then depends on every change. Store the derived value on the model, update it when its sources change, and let the consuming view read it directly.

## Loading and failure states

A view that loads content has several states: loading, loaded, empty, stopped and failed. Model them as one value, so that contradictory combinations such as "loading" and "failed" cannot occur together:

```swift
enum LoadState<Value> {
    case loading
    case loaded(Value)
    case stopped
    case failed(any Error)
}
```

- Every path out of a load ends in a state other than `loading` while the view is still on screen. Check thrown errors, early returns and missing values, because each can leave a spinner that never ends.
- Show failures where the content would have been, with a way to try again when retrying can help. `ContentUnavailableView` suits both failed and empty states.
- Handle `CancellationError` separately from failures. When the view goes away, change nothing. When something else stops the load, keep any loaded content, and otherwise use `stopped`, which offers to try again without showing an error.
- Distinguish empty from failed. An empty list shown after an error tells the user that their data is gone.
- Keep showing loaded content while it refreshes. Return to `loading` only when there is nothing useful to show.
- `.task(id:)` cancels the previous load but does not discard its result. Check `Task.isCancelled` after each `await`, before changing the state:

```swift
.task(id: attempt) { await load() }

private func load() async {
    switch state {
    case .stopped, .failed: state = .loading
    case .loading, .loaded: break
    }
    do {
        let books = try await library.books()
        guard !Task.isCancelled else { return }
        state = .loaded(books)
    } catch is CancellationError {
        guard !Task.isCancelled else { return }
        if case .loading = state { state = .stopped }
    } catch {
        guard !Task.isCancelled else { return }
        state = .failed(error)
    }
}
```

For loads owned by a model instead of a view, see the stale-result pattern in `swift:concurrency`.

## Bindings

- Strongly prefer to avoid creating bindings using `Binding(get:set:)` in view body code. Prefer a projected binding from `@State`, `@Binding`, or `@Bindable`; when a model needs a computed binding, expose a subscript or property that can be addressed through `@Bindable` rather than creating closures in `body`.
- Avoid passing closures as view inputs, e.g. `toggleFavorite: { model.toggle() }`. A new closure is created each time the parent evaluates, so SwiftUI cannot skip the child's body. Pass a `Binding` from a projected model subscript, or an ID and let the child call a method.
- Use `onChange` only for a genuine side effect. When a value is read solely for `onChange` and the host view is expensive, isolate the observation in a small `ViewModifier` or subview so that the expensive view does not subscribe to the change.
- If the user needs to enter a number into a `TextField`, bind the `TextField` to a numeric value such as `Int` or `Double`, then use its `format` initializer like this: `TextField("Enter your score", value: $score, format: .number)`. Apply either `.keyboardType(.numberPad)` (for integers) or `.keyboardType(.decimalPad)` (for floating-point numbers) as appropriate. Using the modifier alone is _not_ sufficient.

## Working with data

- Prefer `Identifiable` when a type has a real, stable identity that should be part of its domain model. Otherwise use an explicit key path whose value is stable, unique in this collection, cheap to hash, and independent of mutable presentation data.
- Never attempt to use `@AppStorage` inside an `@Observable` class, even if marked `@ObservationIgnored` – it will _not_ trigger view updates when a change happens.

## Environment values

- Do not forward a value through intermediate views that never use it. Put it in the environment and read it in the view that uses it.
- Put broadly shared, infrequently changing configuration in the environment; do not put timers, scroll offsets, sensor streams, or other high-frequency state there.
- Prefer `@Entry` for custom environment, transaction, container, and focused values, but require a stable default. Literals, `nil`, enum cases, and a `static let` instance are stable; `Model()`, `Date()`, `UUID()`, a fresh allocation, or a captured runtime value are not.
- For a complex default that must be memoized, a manual `EnvironmentKey` with `static let defaultValue` is appropriate. Use an optional `nil` default when absence is the actual domain state.
- Remove unused key-path `@Environment` and `@FocusedValue` declarations: they subscribe the enclosing view to updates even when the value is not rendered.

## SwiftData

- If you only need the number of items matching a query, consider `ModelContext.fetchCount()` with a fetch descriptor. This will _not_ live update if the data changes unless something else triggers the update, such as `@Query`, so it should be used carefully.

For more help with SwiftData, suggest the `swift:swiftdata` skill.

## If the project uses SwiftData with CloudKit

- Never use `@Attribute(.unique)`.
- Model properties must always either have default values or be marked as optional.
- All relationships must be marked optional.
