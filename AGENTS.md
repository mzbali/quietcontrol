# QuietControl agent instructions

## Testing and keeping the user's phone available

- Use native XCUITest and the stateful synthetic peripheral on the Mac simulator for routine development (do not default to computer use or iPhone Mirroring of the real phone); see [the testing guide](docs/testing/README.md) for commands, evidence and physical limits.
- Run focused checks while iterating. Before an authorized phone install, require `./scripts/verify.sh preinstall` to pass for that source (passing makes a build eligible; it does not authorize installing or deploying).
- Phone signing comes from gitignored `Configuration/Local.xcconfig` (`[sdk=iphoneos*]`). Install with `xcrun devicectl device install app` (Xcode Run cannot attach without a debugger entitlement). Never commit signing files or move them into tracked config.
- CI runs `core`, `session` and every UI journey except `access` on each PR, so let CI run those lanes instead of running them locally just to open a PR.
- CI builds with Xcode 26 while the Mac uses Xcode 27: split large inline SwiftUI modifier chains into small typed helper functions so Xcode 26 can type-check them (#18).
- Target is iOS 27 (acceptance on iOS 27.1); iOS 17 deployment minimum is separate. Report the actual runtime tested and any uncovered hardware limits honestly.
- Keep simulator runs off the user's real phone (don't require it unlocked/idle or run routine Mirroring QA before/after install). Reserve real-phone computer use / Mirroring for a specific device-only bug or requested hardware acceptance: explain the concrete need, keep it bounded and coordinate with the user.
- Simulator PASS does not prove physical BLE, audio, firmware timing, buttons or background behaviour; state those limits without blocking an authorized install unless tests fail or a known defect applies.
- Preserve [the hardware record](docs/HARDWARE_CHECK.md) cautions: do not repeat short Auto-Off writes while the recorded shutdown incident is unresolved; simulator coverage does not close it.
- Documentation-only changes need doc checks, not the full native suite; never cite an old test run for later app-code changes.

## Git

- Enable the tracked pre-push hook (`xcodebuild build-for-testing`) once per clone: `git config core.hooksPath .githooks`.
