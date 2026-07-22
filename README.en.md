<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

# AstrBot Hello World Plugin

A minimal AstrBot plugin template that demonstrates registration, lifecycle hooks, command filtering, event access, logging, and plain-text replies.

## Behavior

After installation, send:

```text
/helloworld
```

The plugin reads the sender name and message content, logs the received message chain, and replies with a greeting.

## Files

- `main.py` — plugin registration and command handler
- `metadata.yaml` — plugin metadata consumed by AstrBot
- `LICENSE` — AGPL-3.0 license text

## Development

Use this repository as a small reference for an AstrBot `Star` implementation. Update the plugin name, author, description, repository URL, and version in both `main.py` and `metadata.yaml` before publishing a derivative plugin.

See the [AstrBot documentation](https://astrbot.app) for installation, packaging, and API details.

## License

[GNU Affero General Public License v3.0](LICENSE)
