# claude-profile-plugins Specification

## Purpose

Manage Claude Code plugin choices per project through confirmed profiles while preserving user defaults and existing local settings.

## Requirements
### Requirement: Independent plugin choices
Profiles SHALL offer Claude Code plugins with On, Off and Inherit independently of Codex.

#### Scenario: Save overrides
- **WHEN** a user edits plugins from both hosts, including a saved ID missing from the local inventory
- **THEN** each host retains only its explicit choices and other profile data stays unchanged

### Requirement: Local sync and restoration
Automatic SHALL apply confirmed profile switches to Claude Code projects only, without changing user defaults, shared settings or unrelated local keys.

#### Scenario: Profiles overlap
- **WHEN** one confirmed profile enables a plugin and another disables it
- **THEN** enable wins and detaching the profiles in turn reveals the remaining choice and then the original local setting

#### Scenario: Untrusted or invalid input
- **WHEN** a profile is unconfirmed, an ID is invalid or the target settings cannot be safely merged
- **THEN** no plugin change from that input is written
