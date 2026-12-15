# BetterTrumpet 3.5.4 (Darkaxt fork)

Integrates upstream through 944e4283 (upstream 3.5.3).

- Track media sessions and cache playback and timeline state to reduce native calls. Keep immediate pinned track and timeline notifications, reject stale events, and wait for native metadata reads to complete.
- Add the interface language setting, open the flyout on the default output, and correct stale device selection caused by a route assigned to BetterTrumpet itself.
- Remove Sentry and the announcements and voting feed. Add installer privacy choices for fresh interactive installs. Portable usage pings default to off until enabled. Existing privacy choices are preserved on silent upgrades.
- Apply automatic update check changes immediately while keeping the Darkaxt update target and the existing installer and portable update paths.
- Retain the fork's static muted tray glyphs, hidden media popup fixes, lifecycle handling, and local release process.

Native rendered UI and live mute tests were not performed. The fork does not publish to WinGet or Chocolatey.
