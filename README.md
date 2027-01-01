![nemr — a lantern-lit lookout above a lake at dusk](./lookout.svg)

I build tools for Minecraft map makers and server operators. I like small, reproducible examples you can run without sharing a private world.

### Can a player get through the build?

[**SchemCheck**](https://github.com/nemrdev/SchemCheck) checks a Java Edition schematic before you paste it. The [Pinewatch example](https://github.com/nemrdev/SchemCheck/blob/main/Pinewatch.schem) has three misplaced blocks, five findings and a nine-step walking route.

[Try the offline HTML](https://github.com/nemrdev/SchemCheck/releases/latest/download/SchemCheck.html) · [Read the example report](https://github.com/nemrdev/SchemCheck/blob/main/Pinewatch.json) · [CLI and guides](https://github.com/nemrdev/SchemCheck#command-line)

The [repaired tower](https://github.com/nemrdev/SchemCheck/blob/main/Pinewatch-fixed.schem) keeps the same nine-step route and clears all five findings. Choose **Show repair** in the English interface to compare the two examples.

### Where did that function call break?

[**mcfunction-links**](https://github.com/nemrdev/mcfunction-links) traces calls through Java data packs. A single typo in a scheduled function can break a chain that starts at a load tag. [See the typo and the fix](https://github.com/nemrdev/mcfunction-links#see-the-typo).

### What can a client see underground?

[**ESPGuard**](https://github.com/nemrdev/ESPGuard) is a Paper plugin for limiting the underground terrain, storage and entity information sent to clients. [Builds and setup notes](https://github.com/nemrdev/ESPGuard/releases)

### How much context do MCP tools waste?

[**mcp-delta**](https://github.com/nemrdev/mcp-delta) is a zero-dependency stdio delta proxy, CLI (`wrap`, `diff`, `budget`, `bench`), agent skill (`SKILL.md`), and PEP 561 typed Python library that stops repeated MCP `tools/call` responses from wasting context window (78–95% payload reduction on synthetic multi-server snapshots). [`pip install mcp-delta`](https://pypi.org/project/mcp-delta/) / `uvx mcp-delta` · [Release v0.2.0](https://github.com/nemrdev/mcp-delta/releases/tag/v0.2.0) · [SKILL.md](https://github.com/nemrdev/mcp-delta/blob/main/skills/mcp-delta/SKILL.md)

### Work in other projects

- [Minestom #3478](https://github.com/Minestom/Minestom/pull/3478) · Support component removal (`!component`) in `ArgumentItemStack` (all CI checks passing).
- [packetevents #1705](https://github.com/retrooper/packetevents/pull/1705) · Preserve `LegacyFlexibleStorage` when resizing pre-1.16 `DataPalette`.
- [misode.github.io #952](https://github.com/misode/misode.github.io/pull/952) · Keep an image file without a parser from blocking JSON edits in a data pack.
- [prismarine-schematic #90](https://github.com/PrismarineJS/prismarine-schematic/pull/90) · Restore the browser viewer example.
- [prismarine-schematic #89](https://github.com/PrismarineJS/prismarine-schematic/pull/89) · Check Sponge v2 round trips across Minecraft versions.

I also work on Python tools for dungeon layouts and MCP tools for comparing server snapshots.

`JavaScript`  `Java`  `Python`  `Paper`  `MCP`  `SQLite`
