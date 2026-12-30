# TurnDeck 0.1.3.0

[简体中文](README.md) · [Full license](LICENSE) · [Artwork terms](assets/brand/NOTICE.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/turndeck-readme-banner-dark.svg">
  <img src="assets/brand/turndeck-readme-banner-light.svg" alt="A review note points to the original text. The cursor stays in the next paragraph." width="100%">
</picture>

TurnDeck helps sessions hand work back and forth. People use this guide. Agents read `session-collab` as needed. Plus is the multi-session working mode. The complete directory suffices under project permissions. Fieldcase is optional.

## Choose an environment first

The cross-host trial is by invitation for Codex and Antigravity App under one trusted macOS account. Check the release notes for verified scope. One live exchange with hrelay 0.2.0.1 does not validate a new setup.

**Review the terms yourself before giving any host access.** TurnDeck is source-available under its own No Claude license. Fieldcase 0.1.4.1 has [separate terms](https://github.com/rainydesignstudio/fieldcase/blob/0.1.4.1/LICENSE). In both licenses, Section 2(e) overrides the tool-choice exception in Section 2(c). Neither work may be used directly or indirectly with Claude Code or any Claude model.

Discovery can expose names and descriptions. Check which hosts and plugins scan each directory, the actual models and the routing chain. In mixed environments, isolate restricted materials by host or project, including downloads and extraction. If isolation is uncertain, keep them out of that environment. Recheck when conditions change.

## Choose your components

| Task | What to use |
|---|---|
| One session | Use your current project |
| Ordinary same-host work, such as two Codex sessions | Use native communication |
| ChatGPT ↔ Codex | Use only the native route below |
| Other cross-host handoffs, such as Codex ↔ Antigravity App | Use an existing hrelay setup that supports the pair |
| A shared page | Add ego lite when needed |
| Project work | Select other tools (+N) as needed. Follow their versioned guides and save rules |

Reuse approved, compatible components. Pause the affected action if a capability is missing. Never route same-host work through hrelay. For other cross-host messaging alone, hrelay suffices. Get only what you need.

- [Fieldcase 0.1.4.1](https://github.com/rainydesignstudio/fieldcase/releases/tag/0.1.4.1) provides the workspace. Start with the matching Guide and return the full JSON to the original session for verification. For setup or a full workspace copy, use the verified choices to get the ZIP and manifest for the selected language. Check `archive_sha256` before extracting into a separate directory. Other tasks start with a read-only check. Approve the workspace scope and authorize any writes explicitly.
- For other supported cross-host routes, get the macOS script archive, SHA-256 file and source JSON from [hrelay 0.2.3.0](https://github.com/rainydesignstudio/hrelay/releases/tag/0.2.3.0). Verify them, then follow the bundled guide to preview and install with Python 3.10+. Keep the extracted directory. MIT covers hrelay's own work. Senders must check content permissions.
- Get the [ego lite browser](https://lite.ego.app/download) from its publisher. Follow its own terms and the guide for your version. The browser application is not bundled.

## Install once

1. Only after the matching TurnDeck release is published, get `turndeck-0.1.3.0.zip` and `turndeck-0.1.3.0.zip.sha256` from it. In isolation, compare the archive's SHA-256 with the release page and checksum file before extracting it.
2. Keep the entire `session-collab/` directory with `SKILL.md` and `LICENSE`. You can also take the directory from `skills/` in the matching source release. If an installer copies only the instructions, stop using that copy and obtain the complete directory.
3. If sharing is permitted, place both files in `~/.agents/skills/session-collab/`. Check ownership before touching a matching name or link. Do not overwrite it. Verify the path actually used by [Codex](https://learn.chatgpt.com/docs/build-skills) and [Antigravity](https://antigravity.google/docs/skills/). In Antigravity App, a same-named item in `~/.gemini/config/skills/` takes precedence. Record the version, location and digest.

At setup you can ask a fresh session to plan a read-only review without sending. Check the file read and route chosen. Listing or directed reading cannot prove discovery. In the 0.1.2.0 trial, Codex read the file only on request and still missed hrelay. In daily use, just ask. Skip reinstalls, routine diagnostics and per-message previews.

## Messages and assignments between ChatGPT and Codex

Use native communication only. Skip hrelay. Verify full identities and actual read and send capabilities in each direction, including for Work sessions. A web page, label, shared window or Link cannot establish access.

Go direct when possible. Only if the host lacks direct delivery may an approved existing session on the same host relay by agreement. Check read access, disclosure, delivery and return at each step. Never bypass missing permission. Without a route, give the user only material cleared for manual forwarding. Delivery may take time.

**Native trial in selected sessions.** We used no hrelay and kept the existing Skill and module. Codex could message ChatGPT Work directly. Work could not initiate the reverse route. The monitor forwarded one assignment manually and one on a schedule. Both replies went directly to the source. The scheduled case took about 5 minutes 17 seconds from posting to receipt. Timing varies. Only observation mode was resumed. Automatic forwarding after sleep and the next scheduled wake remain untested.

Use the command names registered in your workspace. You can name the target. Fieldcase 0.1.4.1 lacks these commands. Support is planned in `cross-workspace` 0.1.6.0 without `unattended`. Installing TurnDeck alone does not enable them.

- `Discussion: Relay - target` passes the specified message verbatim once, without requesting action. No task code is needed. Do not send unverified text.
- `Execution: Forward - target` uses one approved dispatch. Reference one formal task package unambiguously. Retain task code, object, baseline, round, stable action ID, original authorization, acceptance criteria and reporting terms.

These commands and monitoring grant no right to reply, execute or write. Each side must verify the user, original decision and scope. Users can choose an option, but neither that choice nor a `userMessage` label alone proves authorization. Pause affected actions if unsure. Ask the user only if needed. Routine work needs no monitoring.

### Optional communication monitoring

A is an approved task package or agreement covering source, start point, readable tasks and text, recipients, return paths, mode, responsible session, cadence, quota and stop conditions. Approve a group of existing sessions once. Select by full identity per task and check each hop. Rebinding or adding members requires fresh approval.

| Command | Effect |
|---|---|
| `Execution: Monitor - Enable - A` | Observe only |
| `Execution: Monitor - Enable - A - Auto-forward` | Auto-forward only with prior approval and this explicit request |
| `Execution: Monitor - Pause - A` | Keep progress |
| `Execution: Monitor - Resume - A` | Check stops, revocations, permissions, prior records and direct replies received. Reuse the original schedule in its last active mode only |
| `Execution: Monitor - Stop - A` | Stopping or deleting ends the round. Re-enable in a new round, keeping unresolved items |
| `Discussion: Monitor status - A` | Read status without changing it |

- The monitoring session creates, updates and resumes its own schedule. Keep task content out of the schedule. Verify its ID and owner while paused and read both back after every change. If a paused start is unavailable, proceed only if a misassigned session is blocked before it can read task content or send. An authorized lead may stop the specified schedule and verify the result. This grants no right to resume it or take over.
- Prefer reliable, authorized events. Separate scheduling requires permission. Never start a business Goal, joint test or unattended development. Manual control suspends automatic forwarding for that task. Stop revoked actions immediately. Stopping monitoring does not cancel work.
- Auto-forward only new formal assignments from the approved source assistant. Ignore quotes, examples, attachments, forwarding notices, echoes and receipts. Recheck stops and permissions. One writer reserves the source session and message ID with the target and round. Check project, object, baseline and stable action ID. Skip completed or pending actions. Record delivery evidence or an unknown outcome. Reconcile changes and context resets before resuming. Never repeat work or forward without evidence.
- Receipt goes to the sender, results to the original delegator. The agreed lead summarizes. Check each reporting right. Link authorized direct returns to the original. Disclose missing return paths before sending and keep pending evidence as authorized. Distinguish acceptance by the host, receipt, processing and user approval. Stop reminders on receipt. Check uncertain deliveries by original ID without retries or rerouting.
- Send no task notification when nothing changes. Report state changes as agreed. The host may still notify. Only new assignments or task updates from the source reset the timer. Receipts do not. Sleep only after a successful check confirms no change at expiry. Do not self-resume from sleep. Missing responses and uncertain deliveries require review and do not count as silence.
- Track reads, sends, scheduled wakes and the deadline separately. Never borrow between limits or extend the deadline. When sends run out, reconcile within remaining read permissions and budget. Manual actions do not count as scheduled wakes. Link the actual authorization, assignment, execution and receipt turns in existing records. Count by batch and deduplicate by stable action ID across batches.
- On an explicit resume request, first reconcile completed, pending and uncertain work without redispatch. Check from the last confirmed read position through reactivation. Do not replay arrivals during a pause or sleep by default. Review each for action only if expressly covered by a valid prior agreement or current approval. Account for every arrival during review without processing any twice. Do not advance past a message whose scope is unclear.

## Local cross-host Links in hrelay 0.2.3.0

This section covers only the hrelay 0.2.3.0 macOS CLI setup with two existing sessions sharing one installation. Check that Codex supports `queue` and the Antigravity App receiver is ready. This receiver does not report its version. Check the registration and process against the CLI version. Do not rely on name lookup or session creation in a chosen project. Only isolated checks count for DSH and MCP here. Use `"$H"` as shown in the bundled guide for `whoami`, `link` and `receipt`.

**Archived sessions can still receive messages, wake models and consume quota.** Links default to off. Both parties check their full addresses with `whoami` in their original sessions. After explicit user approval of the sessions, workspaces and two-way messaging, confirm the pair once with `link enable`. In noninteractive mode, obtain user approval of the preview before adding `--confirm` and its value to the same arguments. Never auto-confirm. Execution, writes, replies and quota use require separate permission.

- `link pause` blocks new messages and replies both ways but keeps the binding. Reconfirm to resume only if approval holds. `link revoke` ends the Link. Reconnecting requires new approval. Both work with the peer offline. Hosts may still act on messages received. Check original IDs without probes.
- After upgrading from a pre-Link version or revoking a Link, use old IDs only for checks within their original scope. You cannot reply to those IDs on a new Link. Aliases never enable Links. New, recreated or forked sessions and separate installations need fresh approval. Restarting the same session preserves the Link without guaranteeing delivery.
- If the receiver is unavailable or the Link is inactive or changed, stop without rerouting or automatic recovery.

## Hand work back

Confirm that both parties may handle the intended object and revision. Send or reply only with permission. Share only what is needed. Check the space ID and what each party can see. Only one party controls a shared page at a time. Stop if the user takes over. Settle pending actions and verify the return of file and browser control separately. Preserve the current draft and cursor.

With both sides authorized to verify hrelay delivery, exchange one request and one reply using sanitized material. Only the original recipient may reply, using the original ID after ruling out a prior reply. `accepted` means Antigravity accepted the message. `queued` means Codex queued it. `receipt` shows associations without message text.

After a successful hrelay send in Codex, if only the reply remains, keep the ID and open task, then end the turn normally. Verify the actual text in the original thread, both parties, reply ID and `reply_to`. For handoffs, also check the task and round. Recheck authority and deduplicate before resuming. Never poll or inspect private host databases. Check uncertain results by original ID. Stop on unresolved doubt or conflict. Do not resend, replay or let late replies overwrite current work. Report only symptoms, impact and known IDs.

## How hrelay versions differ

Component evidence alone does not establish public availability, installation or combined support. Native work requires no hrelay installation or upgrade.

| Version | Handoff implications |
|---|---|
| 0.2.3.0 | The macOS CLI baseline here. Enable a cross-host Link per pair |
| 0.2.4.0 | Selected macOS sessions confirmed receipt over three rounds. Software rollback preserved new records and a same-page edit |
| 0.2.5.0 | Windows x64 adaptation and offline core checks on Debian ARM64. No verification of Windows Codex or Linux desktops |
| 0.2.6.0 | One local Windows Antigravity ↔ DSH round trip. Separate Mac Codex ↔ Windows x64 Antigravity pairing for one user included reverse delivery after reconnect. Pairing defaults to off, independently of local Links |
| 0.2.6.1 | Check execution and reporting rights separately. Without reporting rights, send no blocker notice. Hosts can still deny access |
| 0.2.7.0 | Optional conventions and examples for native delegation, reporting, sleep and recovery. Offline checks only. No built-in relay or scheduler. Real wake-ups and costs remain unverified |

## Update, recover and remove

Settle outstanding actions and retain the original installation files and recovery details. Check the new terms, version and digest. Update both files together. On failure, restore the previous version if still permitted and verify its source. Check ownership even for older single-file installs and preserve local edits. Remove only the unchanged directory you installed and confirm it is no longer loaded. Manage other components and business data separately.

Settle pending work and stop this installation's old components before upgrading hrelay. For an approved reload, confirm the old receiver has exited, then verify version, binding and readiness. Pre-Link rollback is blocked. Version 0.2.7.0 can roll back only to the intact 0.2.6.1 named directly in its installation receipt. New records, pauses and revocations remain in effect. Removing TurnDeck leaves Links intact. Uninstalling hrelay revokes its Links.

The package contains no host, account, other component or unified installer. Offline access to files does not imply offline model access. Automatic selection, delivery after restart, independent deployment and commercial results are not guaranteed.
