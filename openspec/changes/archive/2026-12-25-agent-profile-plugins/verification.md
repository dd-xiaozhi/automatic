# Windows checks

The Automatic registry contains 19 tools. The profile editor now covers 7 tools with 6 independent native settings groups. The other 12 are listed with their limits in the editor and profiles guide.

- Droid 1.41.0 and Gemini CLI 0.74.1 reported opposite states in two isolated projects synced by Automatic. The fixtures used a local marketplace and a local linked extension. Gemini kept the same user default.
- OpenCode 2.6.7 reported Build without Plan in one project and Plan without the default agent group in the other, using `debug agents --standalone`. Version 1.19.6 ignored the new directive.
- Pi 1.5.2 resolved opposite MCP and codemode choices from the Pi and ThinkRail project files. Its settings and package managers also verified all four built-in switches against opposite user settings. ThinkRail itself was not launched.
- Both the enhanced build and the plugin-only upstream branch passed 264 targeted Rust tests. Focused frontend tests passed on both branches (28 and 24 respectively). Both frontend builds passed.
- The upstream branch's full Vitest run passed 2,908 tests with three TODOs and one existing EPERM failure creating a symlink in the frontend license test. No permissions or assertions were relaxed.
- The enhanced Windows GUI and CLI binaries were built, checked for packaged assets and installed. The EXE command dispatch and CLI version were checked. No macOS or Linux runtime checks were performed.
