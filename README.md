# Zig LSP Marketplace

Claude Code marketplace for Zig language support through ZLS.

## Install

Add the marketplace, then install the plugin:

```sh
claude plugin marketplace add bytebrujo/zig-lsp-marketplace
claude plugin install zig-lsp@zig-tools
```

Restart Claude Code after installing or updating LSP plugins.

## Requirements

This plugin starts the `zls` executable from your `PATH`. Install Zig and ZLS before enabling the plugin:

```sh
brew install zig zls
```

Verify both commands are available:

```sh
zig version
zls --version
```

The Zig and ZLS versions should generally match. For example, use ZLS `0.16.x` with Zig `0.16.x`.

## What It Provides

The plugin registers ZLS for `.zig` and `.zon` files, enabling Claude Code LSP features such as diagnostics, hover information, go-to-definition, find references, and document symbols.

## Validate

Run strict validation before publishing changes:

```sh
claude plugin validate --strict .
claude plugin validate --strict plugins/zig-lsp
```
