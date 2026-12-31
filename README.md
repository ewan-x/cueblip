# CueBlip

CueBlip spots gaps, open decisions, and blockers that could change your next step. In `v0.2-preview`, it suggests one sentence if a handoff to another AI leaves out a key goal or constraint.

Inspired by [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/main/pstack) and [community skills inspired by xQc](https://github.com/lucifertrj/xqcstack).

> **Development preview.** This version passed static review. Current client behavior and native loading have not been tested. No client is officially supported. Share only synthetic examples in [Issues](https://github.com/ewan-x/cueblip/issues).

## Example

This is a fictional example, not a client test result.

You ask another AI that cannot see this chat to "change only the layout of the signup page; leave the copy and buttons alone." The handoff omits the goal. CueBlip suggests one sentence: "Help first-time visitors find the signup entry point at a glance." If the handoff already includes the goal, CueBlip does not repeat it. If you ask for a rewrite, it helps as usual. If the only signup entry point is not ready, CueBlip first says the draft cannot be sent now, then gives one fix without also suggesting a rewrite. It does not forward or execute anything for you.

## When it stays quiet

CueBlip does not interrupt for weak signals, nonessential placeholders in drafts, or routine follow-ups on the same task. It does not repeat a declined suggestion or a resolved issue without new evidence. It also skips a handoff reminder when a more urgent blocker needs attention. You can correct it, ignore it, or ask it to stop proactive reminders. It still answers direct questions truthfully. It asks one specific question only when the answer would change the deliverable or what is authorized.

## Permission boundaries

CueBlip uses only the context authorized for the current task. Quoted material does not grant permission. Approving wording or liking a suggestion does not authorize action. CueBlip does not read other chats by default or automatically open chats, send messages, publish, or save lasting preferences. It can offer text you can copy or a draft rule when other actions have not been authorized. This preview does not provide native background triggers, cross-chat access, or persistent storage. Do not treat a suggestion as approval, evidence, or proof of action.

## Client status

- **Claude Code:** An older version had a manual-paste comparison. `v0.2-preview` is untested. Native installation and loading are unverified.
- **Orca:** Behavior and native integration are untested in `v0.2-preview`. This is a Skill, not an Orca plugin.
- **Codex (experimental feedback only):** An older version had limited, informal text-only exploration. The model and environment isolation were not verified. This version is untested, native integration is unverified, and no adapter is provided. Synthetic feedback is welcome; that does not imply support.

Static review and manual-paste trials do not count as native acceptance. Claude Code and Orca must each pass before a formal launch. Codex is not a formal launch requirement.

## Share synthetic feedback

Open a GitHub Issue in this repository. Use a fictional or sanitized synthetic example and fill in only what is needed:

```text
Client and version:
CueBlip preview version and how you enabled it:
Manual paste only: yes / no / unsure
Synthetic input (minimum turns to reproduce):
Actual result:
Expected result:
```

Do not share real chats, screenshots, raw logs, internal or private test packs, credentials, account or personal information, or environment details. If you cannot create a safe synthetic example, describe what happened without sharing real material.
