# 1.0.3 — 2026-12-15

- Minecraft 26.4 support: built against Paper API 26.4 (build 70). No code changes were needed. Paper 26.4 is still an alpha build, so test it before you put it on a live server.
- Still loads on Paper, Purpur and Folia 1.21 and newer (`api-version: 1.21`, Java 21 bytecode).

Validation: unit tests pass. Real-server tests on two Paper 26.4 build 70 hubs with two bot players connecting as Minecraft 26.4 clients, behind Velocity 4.4.0 and the current BungeeCord build with FlowGate Lite 1.0.9: the plugin enables cleanly, a configured command sends the player to the limbo server, a command for a server the proxy does not allow is refused by the proxy, and there are no errors in the logs.

# 1.0.2 — 2026-11-04

- Folia support: the plugin now declares `folia-supported: true`. It only registers commands and sends plugin messages for the player who ran them, never touching the Bukkit scheduler, worlds or entities.
- Reloads are serialised, so two reloads started from different Folia regions cannot interleave.

# 1.0.1 — 2026-10-16

- Preserve proxy target case; normalize only command names with Locale.ROOT.
- Validate command/target types, control characters, lengths, duplicate command names and unsupported route values.
- Reject failed reloads without losing working routes; unregister removed/owned commands and aliases on reload/disable while preserving unrelated commands.
- Prefer the public Paper command map, with legacy reflection fallbacks and actionable startup failures. Remove mappings by key because current Paper does not support iterator removal.
- Add the default-allow flowgatebridge.use permission, a 500 ms per-player request cooldown, quit/shutdown cleanup and admin tab completion.
- Retain the fixed Connect wire format and outgoing-only trust boundary; replace unnecessary Guava serialization with bounded JDK serialization.
- Upgrade Paper API 1.21.11 snapshot to stable 26.3 build 194; remove the obsolete development server task targeting 1.21. Pin Gradle 9.1 with checksum, reproducible unshaded artifacts, regression tests and CI. Include the existing MIT license in artifacts.
