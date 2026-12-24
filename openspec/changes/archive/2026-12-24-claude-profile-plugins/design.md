## Context

Profiles already control Codex plugins. Claude Code uses JSON settings with local overrides.

## Goals / Non-Goals

Use the same choice semantics for each host. Do not install plugins, add marketplaces or alter user and team settings.

## Decisions

Reuse the profile confirmation check, ID validation, editor and sync lifecycle. Write only enabledPlugins in .claude/settings.local.json under the effective sync directory. Keep a per-directory record of previous values in Automatic's local data folder. Use the existing Claude settings lock and checked atomic writes.

## Risks / Trade-offs

Local settings take priority over shared project settings. Preserve other entries and version constraints. Silent mode stages files under the silent output folder. Claude Code must already have access to the plugin.
