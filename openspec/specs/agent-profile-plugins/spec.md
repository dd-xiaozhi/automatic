# agent-profile-plugins Specification

## Purpose

Control verified native plugin and extension choices across projects without changing personal defaults.

## Requirements
### Requirement: Select plugins by host
Profiles SHALL keep independent explicit choices for Droid, Gemini CLI, OpenCode 2 and the shared Pi and ThinkRail configuration.

#### Scenario: OpenCode 2 directives
- **WHEN** a user changes either of the verified agent plugins
- **THEN** existing package declarations and options survive and no arbitrary package or policy plugin is added

#### Scenario: Save a profile
- **WHEN** a user edits the host controls and saves
- **THEN** each host keeps its own choices, inherited entries are omitted and the confirmation preview names the host

### Requirement: Scope changes to confirmed projects
Automatic SHALL synchronize confirmed choices for active agents, preserve unrelated settings and remove its changes on detach.

#### Scenario: Change or remove a profile
- **WHEN** confirmed profiles overlap, change or are detached
- **THEN** On wins, an inactive host restores its previous settings and other projects keep their choices

#### Scenario: Invalid settings
- **WHEN** settings have an unexpected shape or an unsafe target
- **THEN** Automatic refuses the write without replacing that file

#### Scenario: Silent project
- **WHEN** the project is in silent mode
- **THEN** file changes are staged in the silent output directory and Gemini user settings remain untouched
