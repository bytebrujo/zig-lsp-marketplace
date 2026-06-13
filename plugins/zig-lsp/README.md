# Zig LSP

Claude Code plugin that registers ZLS for Zig projects.

## Requirements

Install Zig and ZLS so both executables are available in `PATH`:

```sh
brew install zig zls
zig version
zls --version
```

The Zig and ZLS versions should generally match.

## LSP Configuration

The plugin starts `zls` over stdio for `.zig` and `.zon` files. Both extensions are mapped to the Zig language id because ZLS and the Zig editor ecosystem treat `.zon` as Zig language support.
