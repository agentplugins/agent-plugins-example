# Agent Plugins Example

A copyable reference package for the [Agent Plugins Specification v1.1](https://agent-plugins.org/specification).

This repository demonstrates the portable core and includes an Agent Skill that helps migrate existing plugins from client-specific formats. It is a reference example, not a substitute for the normative specification; if they differ, the specification wins.

## Layout

```text
agent-plugins-example/
├── plugin.json                         # Required portable manifest
├── skills/                             # Portable Agent Skills
│   └── migrate-agent-plugin/
│       ├── SKILL.md
│       └── references/
│           ├── client-extensions.md
│           ├── migration-guide.md
│           └── validation-checklist.md
├── README.md
└── LICENSE
```

The smallest valid plugin needs only `plugin.json`. This example includes a skill so it is useful as well as structurally illustrative.

## The portable core

Agent Plugins defines three portable component types:

- [Agent Skills](https://agent-plugins.org/plugin-authors/skills) in immediate child directories of `skills/`.
- [MCP servers](https://agent-plugins.org/plugin-authors/mcp-servers) in `mcp.json` at the plugin root.
- [Hooks](https://agent-plugins.org/plugin-authors/hooks) in `hooks.json` at the plugin root.

The [plugin manifest](https://agent-plugins.org/plugin-authors/manifest) schema is closed. Do not add `hooks`, `agents`, `commands`, `mcpServers`, `lspServers`, or arbitrary client fields at its top level.

## Add an extension

[Extensions](https://agent-plugins.org/plugin-authors/extensions) can be specific to one client or shared by multiple clients or tools. An extension can define files, data, or both.

Put extension files in a top-level directory named for the extension's reverse-domain namespace:

```text
example-plugin/
├── plugin.json
├── skills/
└── com.example.extension/
    └── config.json
```

Use the same namespace for extension data in `plugin.json`:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.1.0/plugin.schema.json",
  "name": "example-plugin",
  "extensions": {
    "com.example.extension": {
      "setting": true
    }
  }
}
```

`com.example.extension` is illustrative. Use the namespace and formats defined by the extension. Clients ignore extensions they do not implement.

## Migrate without breaking the existing plugin

Use an additive migration:

1. Add and validate the root `plugin.json` without deleting working platform files.
2. Move or copy reusable skills into `skills/<skill-name>/SKILL.md`.
3. Convert portable MCP servers to root `mcp.json` with explicit transport types.
4. Map supported hooks to their events in `hooks.json`.
5. Keep client-specific behavior in an extension or a separate compatibility package.
6. Test the portable core and every supported client package before removing legacy files.

The included [`migrate-agent-plugin` skill](skills/migrate-agent-plugin/SKILL.md) contains the full migration workflow, artifact mapping, extension strategy, and validation checklist.

## Copy this example

1. Copy this directory and rename it to match your plugin.
2. Update `name`, `version`, `description`, `author`, and other allowed metadata in `plugin.json`.
3. Replace the example skill or add more immediate children under `skills/`.
4. Add `mcp.json` for MCP servers or `hooks.json` for hooks as needed.
5. Add extensions only for namespaces implemented by your target clients.
6. Validate paths, schemas, skills, and each supported client integration.

The directory name and manifest name do not have to match under the portable specification, but keeping them identical is strongly recommended for predictable packaging and discovery.
