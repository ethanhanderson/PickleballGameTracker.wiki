# Decision Record: Store URL Strategy and File Protection (v0.3)

## Context

- The app is local-first for v0.3 with no cross-device sync.
- iOS and watchOS targets have separate processes and should not share a SwiftData store.
- We need a durable, user-transparent store location and appropriate file protection settings.

## Decision

- Store Location (iOS): Application Support directory under the app container at `Application Support/PickleballScoreTracking.iOS/PickleballGames.sqlite`.
  - Hidden from Files app by default, avoids user modification and accidental deletion.
  - Compatible with background tasks and backups.
- Store Location (watchOS): Application Support directory within the watch app container at `Application Support/PickleballScoreTracking.watchOS/PickleballGames.sqlite`.
- App Group: Not used in v0.3. No cross-process sharing between iOS and watchOS stores.
- File Protection (iOS): NSFileProtectionCompleteUntilFirstUserAuthentication ("Complete Until First Unlock").
  - Applied to the store directory, sqlite, and sidecar files (`-wal`, `-shm`).
  - Allows background access after the first device unlock post-boot.
  - Protects data at rest prior to first unlock.
- File Protection (watchOS): Platform default; no override required for v0.3.
- iCloud Backup: Allow by default; exclude only transient or cache-like files if introduced later.

## Rationale

- Application Support is the recommended location for app-managed databases.
- CompleteUntilFirstUserAuthentication balances security and operational availability for typical app usage.
- Avoiding App Groups in v0.3 simplifies the model while we remain single-device and unsynced.

## Consequences

- Backups and restores should operate on DTOs rather than on the raw store files.
- Migration to an App Group (if needed later) will require a one-time store move and migration step.
- The watchOS app will not see iOS data in v0.3; parity of features is maintained via separate stores.

## Implementation Notes

- Helper to resolve and create the directory if missing (platform-specific subfolder):

```swift
func swiftDataStoreURL() throws -> URL {
  let fm = FileManager.default
  let base = try fm.url(
    for: .applicationSupportDirectory,
    in: .userDomainMask,
    appropriateFor: nil,
    create: true
  )
  #if os(watchOS)
  let dir = base.appendingPathComponent("PickleballScoreTracking.watchOS", isDirectory: true)
  #else
  let dir = base.appendingPathComponent("PickleballScoreTracking.iOS", isDirectory: true)
  #endif
  if !fm.fileExists(atPath: dir.path) {
    try fm.createDirectory(at: dir, withIntermediateDirectories: true)
  }
  return dir.appendingPathComponent("PickleballGames.sqlite")
}
```

- Apply file protection to created files/directories on iOS:

```swift
let attributes: [FileAttributeKey: Any] = [
  .protectionKey: FileProtectionType.completeUntilFirstUserAuthentication
]
let fm = FileManager.default
try? fm.setAttributes(attributes, ofItemAtPath: url.deletingLastPathComponent().path)
try? fm.setAttributes(attributes, ofItemAtPath: url.path) // main sqlite
try? fm.setAttributes(attributes, ofItemAtPath: url.appendingPathExtension("-wal").path)
try? fm.setAttributes(attributes, ofItemAtPath: url.appendingPathExtension("-shm").path)
```

## Review and Links

- Linked from: `systems/data/swiftdata-implementation-plan.md` (v0.3 scope, References)
- Related: `systems/data/persistence.md`, `systems/data/storage.md`, `systems/data/modeling.md`
