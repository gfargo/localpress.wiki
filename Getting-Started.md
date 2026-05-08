
This guide will help you install localpress and connect your first WordPress site.

## Installation

### Option 1: Homebrew (Recommended)

```bash
brew install gfargo/localpress/localpress
```

### Option 2: Binary Download

Download the latest binary from [GitHub Releases](https://github.com/gfargo/localpress/releases):

```bash
# macOS (Apple Silicon)
curl -L https://github.com/gfargo/localpress/releases/latest/download/localpress-darwin-arm64 -o /usr/local/bin/localpress
chmod +x /usr/local/bin/localpress

# macOS (Intel)
curl -L https://github.com/gfargo/localpress/releases/latest/download/localpress-darwin-x64 -o /usr/local/bin/localpress
chmod +x /usr/local/bin/localpress

# Linux (x64)
curl -L https://github.com/gfargo/localpress/releases/latest/download/localpress-linux-x64 -o /usr/local/bin/localpress
chmod +x /usr/local/bin/localpress

# Linux (ARM64)
curl -L https://github.com/gfargo/localpress/releases/latest/download/localpress-linux-arm64 -o /usr/local/bin/localpress
chmod +x /usr/local/bin/localpress
```

### Option 3: From Source

Requires [Bun](https://bun.sh) >= 1.1.0:

```bash
git clone https://github.com/gfargo/localpress.git
cd localpress
bun install
bun run build
# Binary will be at ./dist/localpress
```

## Verify Installation

```bash
localpress --version
localpress doctor
```

`doctor` checks that everything is set up correctly, including image processing support.

## Image Processing (sharp)

localpress uses [sharp](https://sharp.pixelplumbing.com/) (libvips bindings) for image optimization, conversion, resizing, and background removal. It's a native module that can't be bundled into single-file binaries.

**How it's installed depends on how you installed localpress:**

| Install method | Sharp handling |
|----------------|---------------|
| Homebrew | Installed automatically via the formula (no action needed) |
| Binary download | Prompted on first `optimize` call — answer "yes" to auto-install |
| From source | Already in `node_modules` |

If you ever see a "sharp is not installed" message, you can run:

```bash
# Auto-install via doctor
localpress doctor --fix

# Or manually
bun install -g sharp
# or:
npm install -g sharp
```

localpress uses smart path discovery — sharp will be found automatically whether it's in Bun's global dir, npm's global, Homebrew, or Yarn's global.

## Enable Shell Completions (Optional)

Tab completion makes localpress much faster to use:

```bash
# Bash
localpress completions bash >> ~/.bashrc

# Zsh
localpress completions zsh >> ~/.zshrc

# Fish
localpress completions fish > ~/.config/fish/completions/localpress.fish
```

Restart your shell or source the config file to activate.

## Keeping Up to Date

```bash
# Homebrew users
brew upgrade localpress

# Binary users — self-update in place
localpress update

# Just check if an update is available
localpress update --check
```

## Connect Your First WordPress Site

### Step 1: Create an Application Password

1. Go to your WordPress admin: `https://your-site.com/wp-admin`
2. Navigate to **Users → Profile**
3. Scroll to **Application Passwords**
4. Enter a name (e.g., "localpress") and click **Add New Application Password**
5. Copy the generated password (it will look like: `xxxx xxxx xxxx xxxx xxxx xxxx`)

### Step 2: Run the Setup Wizard

```bash
localpress init
```

The interactive wizard will guide you through:
- Entering your WordPress site URL
- Choosing a name for this site configuration
- Entering your WordPress username
- Entering the Application Password

### Step 3: Verify Connection

```bash
localpress doctor
```

This command checks:
- REST API connectivity
- Available capabilities
- Installed WordPress plugins
- Authentication

## Your First Commands

### List Media

```bash
localpress list
```

Shows all media items in your WordPress library.

### Run an Audit

```bash
localpress audit
```

Checks for:
- Unoptimized images
- Large files (>1MB)
- Missing alt text
- Display size mismatches
- Duplicate images
- Broken references

### Optimize Images

```bash
# Dry run (see what would be optimized)
localpress optimize --unoptimized

# Actually optimize
localpress optimize --unoptimized --apply
```

### Remove Backgrounds

```bash
localpress remove-bg 123
# Where 123 is the attachment ID
```

## Next Steps

- Learn about all available commands: `localpress --help`
- Set up named optimization profiles: See [Configuration](./Configuration)
- Integrate with AI agents: See [AI Agent Integration](./AI-Agent-Integration)
- Automate with bulk operations: See [Advanced Usage](./Advanced-Usage)