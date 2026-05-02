---
title: "Configuration"
description: "Config files, profiles, and site management"
---

# Configuration

localpress stores configuration in `~/.config/localpress/` (macOS/Linux) or `%APPDATA%\localpress\` (Windows).

## Config File Location

| Platform | Path |
|----------|------|
| macOS/Linux | `~/.config/localpress/config.json` |
| Windows | `%APPDATA%\localpress\config.json` |
| Custom | Set `$XDG_CONFIG_HOME` environment variable |

## Site Configuration

Each WordPress site you connect creates:
1. An entry in `config.json`
2. A SQLite database at `~/.config/localpress/sites/<name>.db`

### Example `config.json`
```json
{
  "activeSite": "production",
  "sites": {
    "production": {
      "url": "https://example.com",
      "username": "admin",
      "appPassword": "xxxx xxxx xxxx xxxx xxxx xxxx",
      "ssh": {
        "host": "example.com",
        "port": 22,
        "username": "wpuser",
        "privateKeyPath": "~/.ssh/id_rsa"
      }
    },
    "staging": {
      "url": "https://staging.example.com",
      "username": "admin",
      "appPassword": "yyyy yyyy yyyy yyyy yyyy yyyy"
    }
  },
  "defaults": {
    "quality": 80,
    "format": "webp",
    "stripMetadata": true
  },
  "profiles": {
    "hero": {
      "quality": 75,
      "format": "webp",
      "maxWidth": 1920,
      "description": "Hero images"
    },
    "thumbnail": {
      "quality": 85,
      "maxWidth": 400,
      "stripMetadata": true
    }
  }
}
```

## Managing Sites

### List Sites
```bash
localpress sites
```

### Switch Active Site
```bash
localpress sites use production
```

### Add a Site
```bash
localpress sites add production --url https://example.com
```

### Remove a Site
```bash
localpress sites remove staging
```

## Optimization Profiles

Profiles are reusable optimization presets.

### Create a Profile
```bash
localpress config set-profile hero --quality 75 --format webp --max-width 1920
```

### Use a Profile
```bash
localpress optimize 123 --profile hero
```

### List Profiles
```bash
localpress config list-profiles
```

### Available Profile Options
- `--quality`: JPEG/WebP/AVIF quality (1-100)
- `--format`: Output format (jpeg, webp, avif, png)
- `--max-width`: Maximum width in pixels
- `--max-height`: Maximum height in pixels
- `--strip-metadata`: Remove EXIF data (true/false)
- `--auto-orient`: Apply EXIF rotation (true/false)
- `--encoder`: Backend encoder (sharp, jsquash)

## Global Defaults

Set defaults that apply to all commands:

```bash
# Set default quality
localpress config set defaults.quality 80

# Set default format
localpress config set defaults.format webp

# Set default concurrency
localpress config set defaults.concurrency 4
```

Defaults are used when options aren't explicitly provided.

## SSH Configuration (WP-CLI)

For replace-in-place operations, localpress can use WP-CLI over SSH.

### Configure SSH
```bash
localpress config set sites.production.ssh.host example.com
localpress config set sites.production.ssh.username wpuser
localpress config set sites.production.ssh.privateKeyPath ~/.ssh/id_rsa
```

### Test SSH Connection
```bash
localpress doctor --ssh
```

## Security Considerations

### Application Passwords
- Stored encrypted in config file
- Can be revoked from WordPress admin at any time
- Scope-limited to media operations only

### SSH Keys
- Private keys never leave your machine
- Use passphrase-protected keys
- Revoke access from hosting control panel if compromised

### Config File Permissions
Config files are created with `0600` permissions (owner read/write only).

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `LOCALPRESS_CONFIG_DIR` | Override config directory |
| `LOCALPRESS_SITE` | Override active site |
| `LOCALPRESS_CONCURRENCY` | Override default concurrency |
| `LOCALPRESS_DRY_RUN` | Force dry-run mode (1=true) |

## Migration

### Backup Config
```bash
cp ~/.config/localpress/config.json ~/backup/localpress-config.json
cp -r ~/.config/localpress/sites ~/backup/
```

### Restore Config
```bash
cp ~/backup/localpress-config.json ~/.config/localpress/config.json
cp -r ~/backup/sites ~/.config/localpress/
```

### Share Config Between Machines
1. Copy `config.json` (redact passwords first)
2. Copy SQLite databases (`sites/*.db`)
3. Ensure SSH keys are available on both machines