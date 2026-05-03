# WP-CLI SSH Setup

localPress uses the WordPress REST API by default — it works against any install with Application Passwords and requires no server access. For operations that need direct filesystem control, localPress delegates to **WP-CLI over SSH**.

## What WP-CLI unlocks

| Capability | REST only | + WP-CLI |
|---|---|---|
| replace-in-place | ✗ (new attachment + references report) | ✓ |
| regenerate-thumbnails | ✗ | ✓ |
| prune-orphans | ✗ | ✓ |
| full-references (rewrite URLs in posts) | ✗ | ✓ |

Run `localpress doctor` at any time to see which capabilities are active.

## Prerequisites

1. **SSH access** to your WordPress server (key-based, passwordless recommended)
2. **WP-CLI installed** on the server — run `wp --info` over SSH to confirm
3. Your SSH public key in `~/.ssh/authorized_keys` on the server

## Configure the SSH block

Open your localPress config:

```bash
localpress config get
# Prints the config file path — typically ~/.config/localpress/config.json
```

Add an `ssh` object to your site entry:

```json
{
  "sites": {
    "my-site": {
      "url": "https://example.com",
      "username": "...",
      "appPassword": "...",
      "ssh": {
        "host": "example.com",
        "user": "deploy",
        "port": 22,
        "wpPath": "/var/www/html"
      }
    }
  }
}
```

### SSH config fields

| Field | Required | Default | Description |
|---|---|---|---|
| `host` | ✓ | — | SSH hostname or IP address |
| `user` | ✓ | — | SSH username |
| `port` | | `22` | SSH port |
| `wpPath` | ✓ | — | Absolute path to WordPress root on the server |
| `identityFile` | | SSH agent | Path to your private key file (e.g. `~/.ssh/id_rsa`) |

## Verify the setup

```bash
localpress doctor
```

You should see `✓ WP-CLI (SSH)` and the previously unavailable capabilities now marked `✓`.

## Common hosting setups

### VPS / DigitalOcean / Linode

Typically straightforward — your SSH user needs read/write access to the WordPress directory. WP-CLI must be installed system-wide (`/usr/local/bin/wp`) or in the user's PATH.

```json
"ssh": {
  "host": "203.0.113.42",
  "user": "ubuntu",
  "wpPath": "/var/www/wordpress"
}
```

### Kinsta / WP Engine / Managed hosts

Managed WordPress hosts expose SSH via a custom port and hostname available in your hosting dashboard. WP-CLI is typically pre-installed.

```json
"ssh": {
  "host": "ssh.mysite.kinsta.cloud",
  "user": "mysite",
  "port": 12345,
  "wpPath": "/www/mysite_123/public"
}
```

### Shared hosting (cPanel)

Many shared hosts (SiteGround, Bluehost) offer SSH access. WP-CLI may need to be installed manually — see [wp-cli.org](https://wp-cli.org/#installing) for a single-file install:

```bash
curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
chmod +x wp-cli.phar
mv wp-cli.phar ~/bin/wp
```

## Troubleshooting

**`✗ WP-CLI (SSH)` after configuring**  
Run `localpress doctor` — the error message will show the exact SSH failure. Common causes:
- Wrong `host`/`user`/`port`
- SSH key not in `authorized_keys` on the server
- `wp` not in PATH for the SSH user (try `which wp` over SSH)
- `wpPath` doesn't match the actual WordPress root (`ls $wpPath/wp-config.php` should succeed)

**Permission denied on replace-in-place**  
The SSH user must own (or have write access to) the `wp-content/uploads/` directory.

**WP-CLI found but `wpPath` wrong**  
WP-CLI looks for `wp-config.php` in `wpPath`. If your WordPress is in a subdirectory (e.g. `/var/www/html/wordpress`), make sure `wpPath` points all the way in.
