> Local-first WordPress tooling.

This wiki serves as the main source of truth for using, configuring, and extending `localpress`.

## What is localPress?

localPress is a CLI tool that processes WordPress media on your local machine and syncs results back to a remote WordPress site via the REST API. No cloud SaaS, no recurring credits, no WordPress plugin required.

## Quick Start

1. **Install**: `brew install gfargo/localpress/localpress`
2. **Connect**: `localpress init --url https://your-site.com`
3. **Audit**: `localpress audit`
4. **Optimize**: `localpress optimize --unoptimized --apply`

## Core Concepts

- **Local processing**: Your laptop's CPU/GPU does the work
- **WordPress integration**: Works via Application Passwords (built into WP core)
- **Idempotent processing**: Unchanged sources are skipped instead of processed twice
- **Reversible by design**: Source and metadata writes capture recovery history for `localpress undo`; explicit keep-original runs skip needless snapshots
- **Vision AI built in**: Local Ollama vision model generates alt text, titles, descriptions, tags, and content-type classification
- **AI agent ready**: First-party MCP server + companion markdown skill

## Documentation Sections

- **[Getting Started](./Getting-Started)** - Installation and first steps
- **[Commands Reference](./Commands-Reference)** - Complete CLI command documentation
- **[Configuration](./Configuration)** - Config files, profiles, and site management
- **[AI Agent Integration](./AI-Agent-Integration)** - Using localpress with Claude Desktop, Cursor, etc.
- **[MCP Setup](./MCP-Setup)** - First-party Model Context Protocol server for agentic workflows
- **[History & Undo](./History-And-Undo)** - Time-machine snapshots for source and metadata changes
- **[Advanced Usage](./Advanced-Usage)** - Bulk operations, automation, workflows
- **[Troubleshooting](./Troubleshooting)** - Common issues and solutions
- **[Development](./Development)** - Contributing, building from source, architecture

## Need Help?

- **GitHub Issues**: [Report bugs or request features](https://github.com/gfargo/localpress/issues)
- **GitHub Discussions**: [Ask questions](https://github.com/gfargo/localpress/discussions)
