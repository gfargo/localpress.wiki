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
        "user": "deploy",
        "port": 22,
        "wpPath": "/var/www/html",
        "identityFile": "~/.ssh/id_ed25519"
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
    "stripMetadata": true,
    "concurrency": 4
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

# Set the default Ollama vision model for `caption`
# (works around `moondream` being the built-in default when you've pulled
# a different vision model)
localpress config set defaults.captionModel llava-llama3:latest
```

Defaults are used when options aren't explicitly provided. For `caption`, the resolution order is `--model <flag>` > `config.defaults.captionModel` > the built-in default (`moondream`).

For supported bulk commands, concurrency resolves as `--concurrency` > `defaults.concurrency` > CPU cores minus one. The setting applies to `optimize`, `convert`, `resize`, `remove-bg`, `caption`, `title`, `describe`, `tag`, `vision`, `classify`, `rename`, `regenerate`, `pull`, `export`, and `import`. Memory-sensitive background removal is capped at two built-in ONNX workers; ZIP export uses one writer, while directory export can run in parallel.

## SSH Configuration (WP-CLI)

For replace-in-place operations and other server-side capabilities, localpress can use WP-CLI over SSH.

See the full [WP-CLI SSH Setup](WP-CLI-SSH-Setup) guide for detailed instructions.

### Configure SSH via init wizard

The easiest way — the wizard prompts for all fields and tests the connection:

```bash
localpress init
```

### Configure SSH manually

```bash
localpress config set sites.production.ssh.host example.com
localpress config set sites.production.ssh.user deploy
localpress config set sites.production.ssh.port 22
localpress config set sites.production.ssh.wpPath /var/www/html
localpress config set sites.production.ssh.identityFile ~/.ssh/id_ed25519
```

### SSH config fields

| Field | Required | Default | Description |
|---|---|---|---|
| `host` | ✓ | — | SSH hostname or IP (not `user@host`) |
| `user` | ✓ | — | SSH username on the server |
| `port` | | `22` | SSH port |
| `wpPath` | ✓ | — | Absolute path to WordPress root (where `wp-config.php` lives) |
| `identityFile` | | ssh-agent | Path to SSH private key |

### Test SSH Connection
```bash
localpress doctor
```

## Security Considerations

### Application Passwords
- Stored locally in the config file; they are not encrypted at rest
- Config files are created with owner-only `0600` permissions on macOS/Linux
- Can be revoked from WordPress admin at any time
- Have the same REST permissions as the WordPress user that created them, so use a least-privilege account

### SSH Keys
- Private keys never leave your machine
- Use passphrase-protected keys
- Revoke access from hosting control panel if compromised

### Config File Permissions
Config files are created with `0600` permissions (owner read/write only).

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `XDG_CONFIG_HOME` | Override the parent directory used for localpress config/cache data on macOS/Linux |
| `MODEL_CHECKSUM_DISABLED` | Set to `1`, `true`, or `yes` only to bypass built-in ONNX model integrity checks |

Site, concurrency, and dry-run overrides are CLI options (`--site`, `--concurrency`, and `--dry-run` / `--apply`), not environment variables.

## Migration

### Export & Import

The fastest way to migrate media between sites:

```bash
# Export from production
localpress export --all --to ./migration.zip --site production

# Import into staging with optimization
localpress import ./migration.zip --optimize --to webp --preserve-ids --site staging
```

The `--preserve-ids` flag reads the manifest from a previous export to restore alt text, titles, captions, and descriptions on the new site.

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
