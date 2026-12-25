# sc-cli

Command-line tool for managing ServerCrate vaults.

**Status:** Scaffold / pre-alpha. Not yet functional. Following along for the v0.1.0 release notification: watch this repo.

## Planned commands

- `sc login` - Authenticate with portal credentials
- `sc vault list` - Show your vaults
- `sc vault rotate-token <vault>` - Rotate the Restic vault token (zero-knowledge: token reveals once locally, never shown server-side)
- `sc snapshot list <vault>` - List snapshots in a vault
- `sc plan upgrade <plan>` - Upgrade your subscription
- `sc billing receipt <invoice>` - Download invoice PDF

## License

MIT (planned)
