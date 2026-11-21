---
name: "capsule"
description: "/p2p:capsule — save or load session context via CAPSULE protocol."
argument-hint: "<context>"
metadata:
  source_id: "CMD_CAPSULE_V9"
  version: "9.0.1"
  module_type: "command"
disable-model-invocation: true
---
P2P command `capsule`.

Paths: `${CLAUDE_PLUGIN_ROOT}` is the plugin root. If it reaches you unsubstituted, or the folder it names does not exist (some hosts name a folder that is not there), find the root by name — the folder that holds `skills/p2p/_preloader.md` — and read the paths below from there.

1. P2P is not yet running in this conversation — read `${CLAUDE_PLUGIN_ROOT}/skills/p2p/SKILL.md` and execute its "Startup" entirely; do not display the menu.
2. Read `${CLAUDE_PLUGIN_ROOT}/skills/p2p/commands/capsule.md` completely and execute the command with the arguments of this call.
