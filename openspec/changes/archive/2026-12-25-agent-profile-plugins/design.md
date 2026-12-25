## Context

The existing profile switches model explicit booleans and omit inherited entries. Host formats and project boundaries differ.

## Goals / Non-Goals

Reuse the confirmation and removal flow. Never install extensions directly, edit a global default or infer plugin switches from skill or MCP support.

## Decisions

Droid shares the enabledPlugins writer with Claude Code. Pi and ThinkRail share one project file and one selector. Gemini CLI stores workspace rules with user extensions. Only an exact working directory rule belongs to Automatic. Skip live Gemini writes in silent mode.

## Risks / Trade-offs

Droid can provision enabled plugins from known marketplaces. Pi needs project trust. Gemini rules apply when launched at the project root. OpenCode 1.19.6 ignores the plugins directive. OpenCode 2 supports ordered ID directives. Restrict it to the two verified built-ins and preserve package declarations.
