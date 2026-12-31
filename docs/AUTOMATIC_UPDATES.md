# Automatic update checks

Scheduled GitHub checks only notify by default. In Settings, enable automatic
installation on the stable channel to install a newer final release and restart
PeterFan on the next scheduled check. Switching to pre-release suspends this
preference. Manual checks never trigger installation. Importing settings leaves
the local installation preference intact.

Automatic and manual installation share the same integrity checks and restart
helper. If the last helper receipt names the offered version, use Install Update
to retry manually. This prevents automatic restart loops after a rollback.

## Check policy

| Event | Next automatic check |
| --- | --- |
| App launch | After 20 seconds |
| Successful discovery | After 6 hours |
| First failed discovery | After 5 minutes |
| Second consecutive failure | After 15 minutes |
| Further consecutive failures | After 1 hour |
| Newer release still uploading verified assets | Same bounded retry schedule; metadata success remains recorded |
| Sleep passes the deadline | Within 30 seconds after the app resumes |
| Manual check | Immediate when no other update action is running; resets the automatic deadline |

A successful discovery resets the failure count. The scheduler uses elapsed wall
clock deadlines and sends one request when overdue; it does not replay missed
intervals after a long sleep. The app must be running to check. Mock mode never
starts real update requests.

Automatic discovery, manual checks, installation and channel changes share one
native update lease. Results are tied to the channel being checked. Changing
channels clears previous release metadata and schedules a fresh check. Failed
channel saves remain failures rather than displaying an unsaved choice.

Settings displays the most recent attempt, last successful check, next automatic
check and retry state. An unavailable network is a failed check, never proof that
the app is current. Malformed release versions are also failed checks. A newer release without complete verified asset metadata is
shown as unavailable for installation; it does not generate a ready-to-install
notification.

Check history survives restart in the native `update-check-history.json` sidecar,
alongside the independent installation result receipt. Only the matching update
channel's last attempt, last successful discovery and last error are restored.
No release metadata, current/available phase or installation readiness is loaded
from this record. The first live check still runs 20 seconds after each launch;
history cannot suppress it or reuse an old deadline. An interrupted attempt is
historical information rather than an indefinitely running check.

Malformed, oversized, unsupported-schema, wrong-channel and future-dated records
fall back to fresh discovery. Non-regular files and symlinks are ignored before
opening, so a FIFO cannot block startup. Writes replace through an owned temporary file;
storage errors do not prevent checks. Mock mode never reads or writes this file.
The file is diagnostic state, separate from user preferences and install receipts.
Optional notifications remain deduplicated per version/channel for the current
app run; notification deduplication resets when the app restarts.

## Verification boundaries

Deterministic policy tests cover startup, successful/manual rescheduling, bounded
failure retries, overdue wake behavior and mutual exclusion. Dashboard tests run
the actual embedded JavaScript against controlled check/receipt states. Browser
fixtures exercise the Rust-generated settings screen without writing user config.
Temporary-path native tests also exercise history round trips, interrupted
attempts, invalid input, atomic replacement, failed-write cleanup and mock
isolation. Restored-history dashboard fixtures must keep stale install actions
disabled until a fresh native release check authorizes them.

A real public-feed lookup confirms service access and version/asset parsing. It
does not prove a newer release was downloaded, installed or relaunched. Those
claims require a published newer release, the installed executable's identity and
the detached install receipt to agree.

Windows custom install paths are preserved from the running executable. The
trusted app embeds its transaction helper rather than executing the downloaded
`install.ps1`. It stages a fixed set of files, verifies their captured SHA-256
hashes again, waits for processes in that exact installation to exit, and retains
previous files through startup confirmation. Copy/startup failure restores the
previous files in reverse order. Other portable installations, unrelated user
files, shortcuts and registry integration are preserved.

Both platforms launch the replacement with a fresh correlation ID. The app
acknowledges only after its tray and popover WebView have remained ready for five
seconds. Helpers match that ID, PID, target version and live executable, then
require additional process survival before recording `installed`. A timeout or
mismatch triggers rollback. This acknowledgement is not an authorization token
or a physical-device/public-OTA acceptance result.

macOS apply helpers use a persistent adjacent native OS lock, preventing app/CLI
helpers from replacing one installation concurrently. A failed bundle removal
never moves the backup into a remaining app directory or reports recovery success.
Windows likewise holds an exclusive stable file lock. Refusing a concurrent helper
must leave the active transaction's receipt alone.

The helpers require writable installation locations and do not request elevation.
Handled I/O and startup failures are tested separately from forced helper
termination or power loss. There is no durable crash-resume journal: after such
an interruption, retained backup files can require manual recovery. Native
Windows fixture tests run the real helper with private synthetic payloads; they
are distinct from installing a signed public release on a user's Windows desktop.

## Local verification — 2026-10-23

The restart-history pass passed 472 Rust tests (7 ignored), 60 Node tests,
native/Windows-target Clippy, Rust 1.88 checks and all 43 smoke checks. FIFO and
symlink cases failed before the non-regular-file guard. The signed arm64 app was
notarized (submission `31cecce3-0c36-471b-b680-4752e61eb9a1` Accepted), stapled,
Gatekeeper accepted and installed with backup and unchanged configuration.
The first real check succeeded 20.165 seconds after startup and wrote history.
After an actual app restart, native logs showed the same attempt/success in an
idle, non-installable state before network work. A fresh check succeeded after
20.161 seconds and scheduled another check 21,600 seconds later. The sidecar is
mode 0600. Source hashes, install and restart evidence are recorded under
`target/update-history/`; the signed product source matches the final committed
tree. This pass does not create a public release or prove newer-version OTA.

Earlier recurring-check implementation evidence:

The full contributor gate passed: 450 Rust tests, 7 ignored, 56 Node tests, native
runner/frontend comparisons, formatting, Clippy and Rust documentation. Windows
MSVC cross Clippy and Rust 1.88 workspace checks passed. All 43 mock/package smoke
checks passed. Browser QA at 440×520 observed visible failed-check details, retry
history, manual recovery, and disabled installation while assets are incomplete.
These browser states use fixtures and send no requests to the actual installer.

A local arm64 candidate from `6c3f279` was Developer ID signed, notarized (Apple
submission `667ef41c-807f-457c-86e9-7e0e9c3a3216` Accepted), stapled and accepted by
Gatekeeper. `/Applications/PeterFan.app` has matching executable/helper bytes,
one native process and unchanged user configuration, with the previous app/config
backed up. Native startup logs show its automatic check began 20 seconds after
startup, completed successfully and scheduled the next check 21,600 seconds after
success. The real feed returned public v1.32.2 while this local app is v1.32.4, so
no upgrade was offered. No new public release or newer-version OTA was performed.

Local receipts: `target/auto-update-runtime-verification.json`,
`target/automatic-update-install.json`, `target/auto-update-contributor.log`,
`target/auto-update-{windows-clippy,msrv,smoke,notary}.log` and
`target/automatic-update/` browser screenshots.
