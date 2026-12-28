# TurnDeck 0.1.2.0

[简体中文](README.md) · [Full license](LICENSE) · [Artwork terms](assets/brand/NOTICE.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/turndeck-readme-banner-dark.svg">
  <img src="assets/brand/turndeck-readme-banner-light.svg" alt="A review note points to the original text. The cursor stays in the next paragraph." width="100%">
</picture>

TurnDeck helps you hand work from one session to another. People use this guide. Agents read `session-collab` when needed. Plus is the multi-session working mode. Fieldcase provides the workspace, hrelay carries messages across hosts, and ego lite provides a shared browser.

## Choose an environment first

This invitation-only trial targets Codex and Antigravity App under one trusted macOS account. See the release notes for verified combinations. One live exchange with hrelay 0.2.0.1 and checks on the new component do not validate the target setup below.

**Review the terms yourself before giving any host access.** TurnDeck is source-available under its own No Claude license. Fieldcase 0.1.4.1 has [separate terms](https://github.com/rainydesignstudio/fieldcase/blob/0.1.4.1/LICENSE). In both licenses, Section 2(e) overrides the tool-choice exception in Section 2(c). Neither work may be used directly or indirectly with Claude Code or any Claude model.

Discovery can expose names and descriptions. Check which hosts and plugins scan each directory, the actual models and the routing chain. In mixed environments, isolate restricted materials by host or project, including downloads and extraction. If isolation is uncertain, keep them out of that environment. Recheck when conditions change.

## Choose your components

| Task | What to use |
|---|---|
| One session | A Fieldcase workspace suffices |
| Sessions on one host | Add TurnDeck and prefer native communication |
| Handoff across hosts | Add hrelay |
| A shared page | Add ego lite when needed |
| Project work | Select other tools (+N) as needed. Follow their versioned guides and save rules |

Reuse approved, compatible components. Pause only the affected action if a capability is missing. Do not route same-host work through hrelay. For cross-host messaging alone, hrelay can be used independently.

- [Fieldcase 0.1.4.1](https://github.com/rainydesignstudio/fieldcase/releases/tag/0.1.4.1) provides the workspace. Start with the matching Guide and return the full JSON to the original session for verification. For setup or a full workspace copy, use the verified choices to get the ZIP and manifest for the selected language. Check `archive_sha256` before extracting into a separate directory. Other tasks start with a read-only check. Approve the workspace scope and authorize any writes explicitly.
- For cross-host messaging, get the macOS script archive, SHA-256 file and source JSON from [hrelay 0.2.3.0](https://github.com/rainydesignstudio/hrelay/releases/tag/0.2.3.0). Verify them, then follow the bundled guide to preview and install with Python 3.10+. Keep the extracted directory. MIT covers hrelay's own work. Senders must check content permissions.
- Get the [ego lite browser](https://lite.ego.app/download) from its publisher. Follow its own terms and the guide for your version. The browser application is not bundled.

## Install once

1. Get `turndeck-0.1.2.0.zip` and `turndeck-0.1.2.0.zip.sha256` from the matching TurnDeck release. In an isolated location, compare the archive's SHA-256 with the release page and checksum file before extracting it.
2. Keep the entire `session-collab/` directory with `SKILL.md` and `LICENSE`. You can also take the directory from `skills/` in the matching source release. If an installer copies only the instructions, stop using that copy and obtain the complete directory.
3. If sharing is permitted, place both files in `~/.agents/skills/session-collab/`. Check ownership before touching a matching name or link. Do not overwrite it. Verify the path actually used by [Codex](https://learn.chatgpt.com/docs/build-skills) and [Antigravity](https://antigravity.google/docs/skills/). In Antigravity App, a same-named item in `~/.gemini/config/skills/` takes precedence. Record the version, location and digest.

In a fresh session, request a read-only review from another session. Check the route and file actually read. A listing alone does not prove the file was read. For discovery alone, send nothing. Skip reinstalls, routine diagnostics and per-message previews in daily use.

## Enable a Link only across hosts

The trial covers two existing sessions sharing one CLI installation. At setup, confirm Codex supports `queue` and the receiver managed by Antigravity App is ready and matches the CLI version. Do not rely on name lookup or session creation in a chosen project. DSH and MCP have isolated component checks only. Run the hrelay subcommands `whoami`, `link` and `receipt` using `"$H"` as shown in the bundled guide.

**Archived sessions can still receive messages, wake models and consume quota.** Links default to off. Both parties check their full addresses with `whoami` in their original sessions. After explicit user approval of the sessions, workspaces and two-way messaging, confirm the pair once with `link enable`. In noninteractive mode, obtain user approval of the preview before adding `--confirm` and its value to the same arguments. Never auto-confirm. Execution, writes, replies and quota use require separate permission.

- `link pause` blocks new messages and replies both ways but keeps the binding. Reconfirm to resume only if approval holds. `link revoke` ends the Link. Reconnecting requires new approval. Both work with the peer offline. Hosts may still act on messages received. Check original IDs without probes.
- After upgrading from a pre-Link version or revoking a Link, use old IDs only for checks within their original scope. You cannot reply to those IDs on a new Link. Aliases never enable Links. New, recreated or forked sessions and separate installations need fresh approval. Restarting the same session preserves the Link without guaranteeing delivery.
- If the receiver is unavailable or the Link is inactive or changed, stop without rerouting or automatic recovery.

## Hand work back

Confirm that both parties may handle the intended object and revision. Send or reply only with permission. Share only what is needed. Check the space ID and what each party can see. Only one party controls a shared page at a time. Stop if the user takes over. Settle pending actions and verify the return of file and browser control separately. Preserve the current draft and cursor.

With both sides authorized to verify cross-host delivery, exchange one harmless request and one reply. Only the original recipient may reply, using the original ID after ruling out a prior reply. `accepted` means Antigravity accepted the message. `queued` means Codex queued it. `receipt` shows associations without message text.

After a successful send in Codex, if only the reply remains, keep the ID and open task, then end the turn normally. Verify the actual text in the original thread, both parties, reply ID and `reply_to`. For handoffs, also check the task and round. Recheck authority and deduplicate before resuming. Never poll or inspect private host databases. Check uncertain results by original ID. Stop on unresolved doubt or conflict. Do not resend, replay or let late replies overwrite current work. Report only symptoms, impact and known IDs.

## Update, recover and remove

Settle outstanding actions and retain the original installation files and recovery details. Check the new terms, version and digest. Update both files together. On failure, restore the previous version if still permitted and verify its source. Check ownership even for older single-file installs and preserve local edits. Remove only the unchanged directory you installed and confirm it is no longer loaded. Manage other components and business data separately.

Settle pending work and stop this installation's old components before upgrading hrelay. For an approved reload, confirm the old receiver has exited, then verify version, binding and readiness. Rollback to pre-Link versions is blocked. Removing TurnDeck leaves Links intact. Uninstalling hrelay revokes its Links.

The package contains no host, account, other component or unified installer. Offline access to files does not imply offline model access. Automatic selection, delivery after restart, independent deployment and commercial results are not guaranteed.
