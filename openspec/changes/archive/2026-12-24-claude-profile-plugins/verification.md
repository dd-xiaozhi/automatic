# Windows verification

- Ran the profile editor, project panel, pending notice and group profile tests on Node 26. All 27 passed. The full Vitest run passed 2,915 tests with 3 TODOs. The existing license symlink test failed with Windows EPERM.
- Ran `cargo test --locked --offline --lib -- claude_plugins codex_plugins codex_cli project_profiles profile_confirmation group_profiles claude_settings_file` in `src-tauri`. All 148 passed.
- Built the frontend with `npm run build`.

## Claude Code 2.1.357

Use an isolated `CLAUDE_CONFIG_DIR` with two inert test plugins, `drawing@local` and `build@local`. Create three temporary Git repositories. Attach one confirmed profile to each with both agents active and the Codex drawing switch opposite to Claude Code's choice. Sync using Automatic's directory sync and check both configuration files. Keep an unrelated environment key in the local Claude Code settings to check preservation.

Run `claude plugin list --json` in each repository, first with both user defaults enabled and again with both disabled. Compare the reported plugin states and verify that the user defaults remain unchanged.

| Project | Drawing | Build | Codex drawing |
| --- | --- | --- | --- |
| Game | On | Off | Off |
| Development | Off | On | On |
| Neither | Off | Off | On |

All six Claude Code checks matched. Codex TOML and the unrelated local key also matched. This checks plugin selection without invoking a model or executing plugin code.
