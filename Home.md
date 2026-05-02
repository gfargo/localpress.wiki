---
title: "localpress Documentation"
description: "Local-compute WordPress media optimization CLI"
---

# localpress Documentation

> "Your laptop, your library."

Welcome to the localpress documentation. This wiki serves as the main source of truth for using, configuring, and extending localpress.

## What is localpress?

localpress is a CLI tool that processes WordPress media on your local machine and syncs results back to a remote WordPress site via the REST API. No cloud SaaS, no recurring credits, no WordPress plugin required.

## Quick Start

1. **Install**: `brew install gfargo/localpress/localpress`
2. **Connect**: `localpress init --url https://your-site.com`
3. **Audit**: `localpress audit`
4. **Optimize**: `localpress optimize --unoptimized --apply`

## Core Concepts

- **Local processing**: Your laptop's CPU/GPU does the work
- **WordPress integration**: Works via Application Passwords (built into WP core)
- **Idempotent operations**: Safe to run repeatedly
- **AI agent ready**: Companion skill teaches agents how to use it

## Documentation Sections

- **[Getting Started](./Getting-Started)** - Installation and first steps
- **[Commands Reference](./Commands-Reference)** - Complete CLI command documentation
- **[Configuration](./Configuration)** - Config files, profiles, and site management
- **[AI Agent Integration](./AI-Agent-Integration)** - Using localpress with Claude Desktop, Cursor, etc.
- **[Advanced Usage](./Advanced-Usage)** - Bulk operations, automation, workflows
- **[Troubleshooting](./Troubleshooting)** - Common issues and solutions
- **[Development](./Development)** - Contributing, building from source, architecture

## Need Help?

- **GitHub Issues**: [Report bugs or request features](https://github.com/gfargo/localpress/issues)
- **GitHub Discussions**: [Ask questions](https://github.com/gfargo/localpress/discussions)
- **Email**: griffenfargo@gmail.com