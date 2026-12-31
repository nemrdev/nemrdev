![merp — a lantern-lit lookout above a lake at dusk](./lookout.svg)

I build tools for Minecraft map makers and server operators. I like small, reproducible examples you can run without sharing a private world.

### Can a player get through the build?

[**SchemCheck**](https://github.com/mertobabapiro/SchemCheck) checks a Java Edition schematic before you paste it. The [Pinewatch example](https://github.com/mertobabapiro/SchemCheck/blob/main/Pinewatch.schem) has three misplaced blocks, five findings and a nine-step walking route.

[Try the offline HTML](https://github.com/mertobabapiro/SchemCheck/releases/latest/download/SchemCheck.html) · [Read the example report](https://github.com/mertobabapiro/SchemCheck/blob/main/Pinewatch.json) · [CLI and guides](https://github.com/mertobabapiro/SchemCheck#command-line)

The [repaired tower](https://github.com/mertobabapiro/SchemCheck/blob/main/Pinewatch-fixed.schem) keeps the same nine-step route and clears all five findings. Choose **Show repair** in the English interface to compare the two examples.

### Where did that function call break?

[**mcfunction-links**](https://github.com/mertobabapiro/mcfunction-links) traces calls through Java data packs. A single typo in a scheduled function can break a chain that starts at a load tag. [See the typo and the fix](https://github.com/mertobabapiro/mcfunction-links#see-the-typo).

### What can a client see underground?

[**ESPGuard**](https://github.com/mertobabapiro/ESPGuard) is a Paper plugin for limiting the underground terrain, storage and entity information sent to clients. [Builds and setup notes](https://github.com/mertobabapiro/ESPGuard/releases)

### Work in other projects

- [misode.github.io #952](https://github.com/misode/misode.github.io/pull/952) · Keep an image file without a parser from blocking JSON edits in a data pack.
- [prismarine-schematic #90](https://github.com/PrismarineJS/prismarine-schematic/pull/90) · Restore the browser viewer example.
- [prismarine-schematic #89](https://github.com/PrismarineJS/prismarine-schematic/pull/89) · Check Sponge v2 round trips across Minecraft versions.

I also work on Python tools for dungeon layouts and MCP tools for comparing server snapshots.

`JavaScript`  `Java`  `Python`  `Paper`  `MCP`  `SQLite`
